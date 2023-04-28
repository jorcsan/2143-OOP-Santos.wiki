multiple inheritance is when a subclass inherits from two or more base classes. For example the "fighter" class below inherits from
the base classes "character" and "weapon."





Example:

```c++

class Character {
public:
    virtual void attack() = 0;
    virtual void defend() = 0;
};

class Weapon {
public:
    virtual void attack() = 0;
};

class Fighter : public Character, public Weapon {
public:
    void attack() override {
        // Perform fighter-specific attack
    }

    void defend() override {
        // Perform fighter-specific defense
    }
};


```

![image](https://user-images.githubusercontent.com/123038198/235227311-57bcc357-aa67-439f-948b-09ac8753b5fa.png)
