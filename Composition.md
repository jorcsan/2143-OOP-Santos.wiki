composition is when a class has objects of another class as a data member. It is often compared and contrasted with inheritance.
It can be described as a "Has-a" relationship between objects.


Example:

```c++

class Weapon {
public:
    virtual void attack() = 0;
};

class Sword : public Weapon {
public:
    void attack() override {
        // Perform sword attack
    }
};

class Character {
public:
    void set_weapon(Weapon* weapon) {
        weapon_ = weapon;
    }

    void attack() {
        weapon_->attack();
    }

private:
    Weapon* weapon_;
};


```