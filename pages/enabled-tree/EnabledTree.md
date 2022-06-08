# Task

Древовидная структура узлы которой можно включать и выключать.
Если родительский узел выключен, то и все дочерние узлы выключены.
При включении родительского узла все дочерние узлы должны возвращать свое исходное состояние.
Т.е. при выключении/включении родительского узла не происходит перезапись состояния дочерних узлов.
Результирующее состояние каждого узла считается с учетом состояния его родителей.
Достаточно первого выключенного предка чтобы считать узел выключенным.

# Research




## Вариант для одиночного объекта:

```cpp
struct Object
{
    bool IsEnabled() const { return isEnabled_; }
    void SetEnabled(bool isEnabled) { isEnabled_ = isEnabled; }
    bool isEnabled_;
};
```




## Вариант с перезаписью состояния:

```cpp
struct Node
{
    bool IsEnabled() const 
    { 
        return isEnabled_; 
    }
    
    void SetEnabled(bool isEnabled) 
    { 
        for (auto child : children_)
            child.SetEnabled(isEnabled);
        isEnabled_ = isEnabled 
    }
    
    bool isEnabled_;
    std::vector<Node> children_;
};
```

Минусы:

- Теряем начальное состояние.
- Если сначала выключаешь на верхнем уровне, а потом включаешь на нижнем, то все будет включенно, а это неправильно.
  Должен включиться дочерний объект, но глобально они все должны остаться выключенными.




## Вариант с локальным и глобальным состоянием:

```cpp
struct Node
{
    bool IsEnabled() const 
    { 
        return isEnabled0_ && isEnabled_; 
    }
    
    void SetEnabled(bool isEnabled, bool isEntryPoint /*shouldAffectInitValue*/ /*calledFromOutside*/ ) 
    { 
        for (auto child : children_)
            child.SetEnabled(isEnabled, false);
        
        if (isEntryPoint)
            isEnabled0_ = isEnabled ;
        else
            isEnabled_ = isEnabled;
    }
    
    bool isEnabled0_;  //  local,  inside
    bool isEnabled_;   // global, outside
    
    std::vector<Node> children_;
};
```

Минусы:

- нельзя получить только локальное значение.




### Как проверить нужно ли в действительности менять значение при вызове ```SetEnabled```?

```is_enabled(side_effect) = enabled0 && enabled```

| side_effect | enabled0 | enabled | output |
| ----------- | -------- | ------- | ------ |
| true        | true     | true    | true   |
| true        | false    | false   | false  |
| true        | false    | true    | false  |
| true        | true     | false   | false  |
| ----------- | -------- | ------- | ------ |
| false       | true     | true    | true   |
| false       | false    | false   | false  |
| false       | false    | true    | false  |
| false       | true     | false   | true   |
| ----------- | -------- | ------- | ------ |

Если ```side_effect == false```, то по сути работаем с ```enabled0```.

Если ```side_effect == true```, то менять будем ```enabled```.
Если ```enabled0``` и ```enabled``` скрыты, то нельзя понять в каком состоянни ```enabled```.

```cpp
bool IsEnabled() const 
{ 
    return isEnabled0_ && isEnabled_; 
}

void SetEnabled(bool isEnabled, bool isSideEffect)
{
    if (IsEnabled() == isEnabled)
        return;

    if (isSideEffect)
        isEnabled_ = isEnabled;
    else
        isEnabled0_ = isEnabled ;
}

// isEnabled=true, isSideEffect=true, isEnabled0_= true, isEnabled_= true : return - OK
// isEnabled=true, isSideEffect=true, isEnabled0_= true, isEnabled_=false : isEnabled_ = true - OK
// isEnabled=true, isSideEffect=true, isEnabled0_=false, isEnabled_= true : isEnabled_ = true - BAD, делаем лишнее присваивание, остается выключенным по итогу
// isEnabled=true, isSideEffect=true, isEnabled0_=false, isEnabled_=false : isEnabled_ = true - BAD, остается выключенным по итогу
```

Not clear.




## Вариант с локальным и глобальным состоянием с разными методами:

```cpp
struct Node
{
    bool IsLocalEnabled() const 
    { 
        return isLocalEnabled_; 
    }
    
    void SetLocalEnabled(bool isLocalEnabled) 
    { 
        isLocalEnabled_ = isLocalEnabled;
        // Выключили, а нижние уровни не выключились.
    }

    bool IsGlobalEnabled() const 
    { 
        return isGlobalEnabled_ && isLocalEnabled_; 
    }
    
    void SetGlobalEnabled(bool isGlobalEnabled, bool isCalledFromOutside=true) 
    {
        // Если пришли изнутри то не трогаем локальное значение.
        // Если пришли изнутри то меняем глобальное значение.
        if (isCalledFromOutside)
            SetLocalEnabled(isGlobalEnabled);
        else
            isGlobalEnabled_ = isGlobalEnabled;
        
        auto result = isGlobalEnabled_ && isGlobalEnabled;
        
        for (auto child : children_)
            child.SetGlobalEnabled(result, false);
    }

    bool isLocalEnabled_;
    bool isGlobalEnabled_;  // приходит всегда с верхнего уровня.
    
    std::vector<Node> children_;
};
```

Выводы:

- ```IsEnabled``` всегда должен по умолчанию возвращать глобальное состояние.
  Но нужен способ получить и локальное - ```IsLocalEnabled```.
- ```SetEnabled``` должен всегда обновлять состояние и дочерних элементов.
  Текущий элемент выключается или включается. А у дочерних обновляется глобальный флаг.




## ```IsEnabled```, ```IsLocalEnabled```, ```SetEnabled```

```cpp
struct Node
{
    bool IsLocalEnabled() const { return  isLocalEnabled_; }

    bool IsEnabled() const { return isGlobalEnabled_ && IsLocalEnabled(); }
    
    void SetEnabled(bool isEnabled, bool isCalledFromOutside=true)
    {
        if (isCalledFromOutside)
        {
            if (isLocalEnabled_ == isEnabled)
                return;
            isLocalEnabled_ = isEnabled;
        }
        else
        {
            if (isGlobalEnabled_ == isEnabled)
                return;
            isGlobalEnabled_ = isEnabled;
        }
            
        bool isChildGlobalEnabled = IsEnabled();
        for (auto child : children_)
            child.SetEnabled(isChildGlobalEnabled, false);
    }

    bool isLocalEnabled_;
    bool isGlobalEnabled_;
    
    std::vector<Node> children_;
};

struct AnotherNode
{
    void SetEnabled(bool isEnabled, bool isCalledFromOutside=true)
    {
        bool oldState = IsEnabled();
        Node::SetEnabled(isEnabled, isCalledFromOutside);
        bool newState = IsEnabled();
        
        if (oldState == newState)
            return;
            
        // Do something
    }
}
```

Минусы:

- Дочерний узел должен уже сущестовать на момент вызова ```SetEnabled``` у родительского.
