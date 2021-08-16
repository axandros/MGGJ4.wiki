AAbstractFighter is the code class that encapsulates the functionality of a generic fighter for this game.
There is also the [AbstractFighter_BP](https://github.com/axandros/MGGJ4/wiki/Abstract-Fighter-(Blueprint)) class, which is an extension to allow blueprint modification.  All fighters should inherit from the blueprint class.

# Public
## Methods
`void TakeDamage(float damageToTake)` Allows the game to deal damage to the fighter.  (Should be) Callable in Blueprints.

 ` void SetAsPlayerOne (bool playerOne)` Used by the Fighting Game Mode to tell the fighter which player it is.  Callable in Blueprints.

### Getters
 `static float GetMaxHealth()` Returns the _MAX_HEALTH value.

 `float GetHealthPercent()` Returns the amount of health the fighter has left, as a percentage between 0 and 1 inclusive.



# Protected
## Variables
 `float _health` The current health of the fighter.  When this reaches 0, they are knocked out.

 `bool _isPlayerOne` This is meant as an indicator for which fighter this one is.  Player one will start on the left side of the screen, player two will start on the right side of the screen.  This value is stored to make it easier to see which one this is, and will be set by the game mode.

## Methods
 `void MoveRight(float Val)` Controls the left/right movement of the character.  This is called through the Character Input Component.

 `void Tick(float deltaTime)` AActor's tick function.  I will be using it for update rotation if/when I put that back into code.

 `virtual void SetupPlayerInputComponent(class UInputComponent* InputComponent) override` APawn's player input setup, used directly from the template character's setup.

### Input Handlers
I'm not sure how I'm handling input yet, so these functions are placeholders.  Each corresponds to a button on the controller.

 `void HandleJab()`

 `void StopJab()`

 `void HandleStrike()`

 `void StopStrike()`

 `void HandleGuard()`

 `void HandleJump()`


# Private
## Variables
 `static const float _MAX_HEALTH` A constant value indicating the maximum health a fighter can have.  We are using a 0-100 scale in this game.

## Methods