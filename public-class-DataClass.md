## Class that saves/loads the game and holds all current data needed for the game.

Carlo's Note: I won't post the entire class here, you can go to the source to see it.  What I will do is post examples to how to use this class and what it's public methods are.

**public void LoadSave(FileIO saveFile)**
- Loads any previous save files.

Use:

    game.getData().LoadSave(game.getFileIO()); //  Loading the save file

Note: We only need this once in the titles screen when the game starts.

***

**public void SaveGame(FileIO saveFile)**
- Saves the game

Use:

    game.getData().SaveGame(game.getFileIO());

Note: We shouldn't overuse this, but of course let's make sure the player does not lose their progress.

***

**All the getter methods**
- These return all the data needed to display, level, HP, inventory, etc.

		public int GetPetChoice() {return petChoice;}
		public int GetPetLevel() {return petLevel;}
		public int GetPetExperience() {return petExperience;}
		public int GetMoney() {return money;}
		public int GetUnlockedLevel() {return unlockedLevel;}
		public int GetNumOfItem1() {return numOfItem1;}
		public int GetNumOfItem2() {return numOfItem2;}
		public int GetNumOfItem3() {return numOfItem3;}
		public int GetNumOfItem4() {return numOfItem4;}
		public int GetNumOfItem5() {return numOfItem5;}
		public float GetHappiness() {return happinessLvl;}
		public float GetHunger() {return hungerLvl;}
		public int GetHP() {return hp;}
		public int GetMaxHP() {return maxHP;}
		public int GetAtkPower() {return atkPower;}

Use:

    currentLevel = game.getData().GetPetLevel();

***

**public void SetPetChoice(int choice)**
- Pass in an int to set the pet choice

***

**public void SetUnlockLevel(int level)**
- Pass in an int to set the current unlock level

***

**public void SetPetExperience(int newExp)**
- Pass in any new Exp.  The method will do the calculations for any new level reached.

***

**public void AddHappiness(float hapinessDiff)**
- Pass in a float between 0.0f and 1.0f
- Pass in a positive number to increase happiness
- Pass in a negative number to lower the happiness

***

**public void AddHunger(float hungerDiff)**
- Pass in a float between 0.0f and 1.0f
- Pass in a positive number to increase hunger
- Pass in a negative number to lower the hunger

***

**public void AddHP(int hpDiff)**
- Pass in an int
- Pass in a positive number to increase health (ex: potions)
- Pass in a negative number to decrease health (ex: damage)

***

**public void AddMoney(int moneyDiff)**
- Pass in an int
- Pass in a positive number to increase money (ex: win a battle)
- Pass in a negative number to decrease money (ex: buy something)

***

**Manipulating the inventory**
- There are 5 different items currently, this system may change in the future.
- Each method is AddItem + "The item number" and you pass in itemDiff.

Example for item 2:

    public void AddItem2(int itemDiff)

- Pass in an int
- Pass in a positive number to increase inventory stock (ex: buy)
- Pass in a negative number to decrease inventory stock (ex: use) 
