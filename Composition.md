


###Example:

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