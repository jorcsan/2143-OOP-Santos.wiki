When a subclass inherits from a base class. It gets access to all public methods and protected members. Inheritance can be described
as a "is a" relationship. 

![Inheritance](https://www.google.com/url?sa=i&url=https%3A%2F%2Fyhscs.y115.org%2Fapcs%2Flessons%2FjavaInheritancePolymorphism.php&psig=AOvVaw1Rv2YMxHdDn3gpvcv6cGvy&ust=1681412426385000&source=images&cd=vfe&ved=0CA0QjRxqFwoTCODZ9sWDpf4CFQAAAAAdAAAAABAI)


Example:

```c++

class Character {
public:
    virtual void attack() = 0;
    virtual void defend() = 0;
};

class Warrior : public Character {
public:
    void attack() override {
        // Perform warrior-specific attack
    }

    void defend() override {
        // Perform warrior-specific defense
    }
};

class Mage : public Character {
public:
    void attack() override {
        // Perform mage-specific attack
    }

    void defend() override {
        // Perform mage-specific defense
    }
};

```