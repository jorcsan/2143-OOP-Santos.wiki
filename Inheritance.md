When a subclass inherits from a base class. It gets access to all public methods and protected members. Inheritance can be described
as a "is a" relationship. 

![image](https://user-images.githubusercontent.com/123038198/231558609-19b2b2ac-e41c-4ca8-9e24-78655d092743.png)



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