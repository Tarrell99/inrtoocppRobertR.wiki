#  Requirements

### Description of Problem.

- *Name*: Battle Arena
  
- *Problem* *Statment*:
    - A simulator that has two teams fight into one is left.

- *Problem* *Specification*: 
  - There are two teams that fight into one team has all of its members are defeated.

- *Reuirements* :
    - A custom class is used to instantiate members of each force

    - The class stores a health variable, in addition to other information
    -   The game contains two arrays, each containing instances of the custom class. These arrays make up the opposing forces.
    -   During each turn, members of each force must ‘fight’. Upon completion of each turn the members of each force are sorted according to health.
    - When all members of a force have been defeated, a game-over message is displayed.

- *Input Information* :  
  - N/A 

- *Input Items*: 
    - N/A

- *Output Information* : 
    - A information message will pop up telling the user to pick a team sit, back and enjoy the simulator .

- *User Interface Information*: 
    - The only user information needed is the enter key.

# Design Documentation 

## system architecture Description

| Hero.h | 
|------|
|m_Health|
| m_Power |
|M_Name|
|Hero()|
|Fight(Hero& Other);|
|isalive();|
|TakeDamge(int amout);|
|operator == (Hero&other);|
|GetHealth();|
|getName(const char*);|
|sayName();|

|Stack.h|
|-------|
|mData[4];|
|mcount;|
|Top();|
|Pop();|
|push(Hero*);|
|isEmpty();|
|isFull();|

|Game.h|
|------|
|Hero Battle(Hero*, Hero*, Hero*, Hero*);|

## Information About the object:

-   Class:
  
    - Name : Hero
    - Description: Calles the Hero class
    - base Class: N/A
- Class Attributes:
    - Name: m_Health 
        - Description: tells what the Heros HP is
        - Type: int 
        - Rangge of Acceptable Values: 100
    - Name: m_Power
        - Description: gives the hero his power
        - type: int
        - Range of Acceptable Values: 1-25
    - Name: m_Name
        - Description: alows me to name the heros
        - Type: const char*
        - Range of Acceptable values: Characters
  
-  Operations:
    
     - Prototype: Hero();
         - Description: Defaut consturctor
         - Pre-conditions: Hero is made
         - Post-conditions: m_Health = 100, m_Power = rand() and 
         - the affects are public     
    - Prototype: fight(Hero&);
         - Description: Allows two Heros to take Hp from onether 
         - Pre-conditions: Two Heros are put up to fight
         - Post-conditions: m_Health is - m_Power =rand() and the affects are public
    - Prototype: isAlive();
         - Description: Tells if the Hero can fight
         - Pre-conditions: The hero is alive
         - Post-conditions: m_Health is lowerand the affects are public     
    - Prototype: TakeDamge(int amount);
         - Description: Tell the hero how muc damge he took or dealt
         - Pre-conditions: Hero is made
         - Post-conditions: m_Health is lower and 
         - the affects are public     
         - 
- Name: Stack
    - Description: creates the teams 
    - Base Class: N/A 




# Implementation Documentation

``` c++
- Hero.h
#pragma once

#include <iostream>



class Hero

{

private:

	int m_Health;

	int m_Power;

	const char* m_Name;

public:

	Hero();

	void Fight(Hero& other);

	bool isAlive();

	void TakeDamage(int amount);

	bool operator == (Hero & other);

	int GetHealth();

	void getName(const char*);

	void sayName();

	

	



};
- Hero.cpp
#include "Hero.h"



//the hp power and name all off heros

Hero::Hero()

{

	m_Health = 100;



	m_Power;



	m_Name = new char [255];

}

// retrus hp

bool Hero::operator == (Hero & other)

{

	return m_Health == other.m_Health && m_Health == other.m_Health;

}

// nothing 

int Hero::GetHealth()

{

	

	return m_Health;

}

// gets the name form m_name

void Hero::getName(const char* heroName)

{

	m_Name = heroName;

}



void Hero::sayName()

{

	std::cout << m_Name;

}





void Hero::Fight(Hero & other)

{

	m_Power = rand() % 25 + 1;

	other.TakeDamage(m_Power);

	

}



bool Hero::isAlive()

{

	if (m_Health > 0)

	{

		return true;

	}

	return false;

}





void Hero::TakeDamage(int effct)

{

	m_Health -= effct;

	std::cout <<  m_Name << " took..." << effct << "damsge" << std::endl;

	

}

- Stack.h
#pragma once

#include "Hero.h"



class Stack

{

private:

	Hero mData[4];//array

	int mCount;// index



public:

	// tells what is on the top of the stack

	Hero Top();





	// pops off the top of the stack to have the hero fight

	bool Pop();



	// pushes the hero in to the stack and then puts the winner in the winner stack 

	bool Push(Hero*);



	// tells me if the stack is empty

	bool isEmpty();



	// tells me if the stack is full

	bool isFull();



};

- Stack.cpp
#include "Stack.h"



Hero Stack::Top()

{

	Hero* myTop = &mData[0];

	mData[mCount];

	return mData[mCount];

}







bool Stack::Pop()

{

	mData[mCount - 1];

	mCount--;

	return true;

}



// looks at all  the hero in the stack 

bool Stack::Push(Hero* Fighter)

{

	if (mCount < 4) 

	{

		mData[mCount] = *Fighter;

		mCount = mCount + 1;

	}

	else

	{

		return false;

	}

}



// tells me if the stack is empty

bool Stack::isEmpty()

{

	if ( mCount == 0 )

	{

		return true;

	}

	

}



// tells me if the stack is full

bool Stack::isFull()

{

	if (mCount == 4)

	{

		return true;

	}

	

}
- Game.h
#pragma once

#include "Stack.h"



class Game

{

public:

	// will work but for only two fighters

	//Hero Battle(Hero &fighter1 , Hero &fighter2)

	Hero Battle(Hero*, Hero*, Hero*, Hero*);

};
Game.cpp
Hero Game::Battle(Hero* fighter1, Hero* fighter2, Hero* fighter3, Hero* fighter4)

{











	while (fighter1->isAlive() && fighter2->isAlive())

	{

		fighter1->sayName();

		std::cout << " " << fighter1->GetHealth() << std::endl;

		fighter2->sayName();

		std::cout << " " << fighter2->GetHealth() << std::endl;



		fighter2->Fight(*fighter1);

		fighter1->Fight(*fighter2);



		system("pause");





		system("cls");

	}

	while (fighter3->isAlive() && fighter4->isAlive())

	{

		fighter3->sayName();

		std::cout << " " << fighter3->GetHealth() << std::endl;

		fighter4->sayName();

		std::cout << " " << fighter4->GetHealth() << std::endl;



		fighter4->Fight(*fighter3);

		fighter3->Fight(*fighter4);



		system("pause");



		system("cls");

	}



	// if team one did not lose anyone

	if (fighter1->isAlive() && fighter3->isAlive())

	{

		fighter1->sayName();

		std::cout << " " << std::endl;

		std::cout << fighter1->GetHealth() << std::endl;

		std::cout << " " << std::endl;

		fighter3->sayName();

		std::cout << " " << std::endl;

		std::cout << fighter3->GetHealth() << std::endl;

		std::cout << " " << "Won " << " " << std::endl;

	}

	// if team two did not lose anyone->

	else if (fighter2->isAlive() && fighter4->isAlive())

	{

		fighter2->sayName();

		std::cout << " " << std::endl;

		std::cout << fighter2->GetHealth() << std::endl;

		std::cout << " " << std::endl;

		fighter4->sayName();

		std::cout << " " << std::endl;

		std::cout << fighter4->GetHealth() << std::endl;

		std::cout << " " << "Won " << " " << std::endl;

		return *fighter2, *fighter4;

	}

	else if (fighter1->isAlive() && fighter4->isAlive())

	{

		while (fighter1->isAlive() && fighter4->isAlive())

		{

			fighter1->sayName();

			std::cout << " " << fighter1->GetHealth() << std::endl;

			fighter4->sayName();

			std::cout << " " << fighter4->GetHealth() << std::endl;



			fighter4->Fight(*fighter1);

			fighter1->Fight(*fighter4);

		}

		if (fighter1->isAlive())

		{

			fighter1->sayName();

			std::cout << " " << std::endl;

			std::cout << fighter1->GetHealth() << std::endl;

			std::cout << " " << "Won " << " " << std::endl;

			return *fighter1;

		}

		else if (fighter4->isAlive())

		{

			fighter4->sayName();

			std::cout << " " << std::endl;

			std::cout << fighter4->GetHealth() << std::endl;

			std::cout << " " << "Won " << " " << std::endl;

			return *fighter4;

		}



		system("pause");

	}

	

	else if (fighter2->isAlive() && fighter3->isAlive())

	{

		while (fighter2->isAlive() && fighter3->isAlive())

		{

			fighter3->sayName();

			std::cout << " " << fighter3->GetHealth() << std::endl;

			fighter2->sayName();

			std::cout << " " << fighter2->GetHealth() << std::endl;



			fighter2->Fight(*fighter3);

			fighter3->Fight(*fighter2);

		}

		if (fighter2->isAlive())

		{

			fighter2->sayName();

			std::cout << " " << std::endl;

			std::cout << fighter2->GetHealth() << std::endl;

			std::cout << " " << "Won " << " " << std::endl;

			return *fighter2;

		}

		else if (fighter3->isAlive())

		{

			fighter3->sayName();

			std::cout << " " << std::endl;

			std::cout << fighter3->GetHealth() << std::endl;

			std::cout << " " << "Won " << " " << std::endl;

			return *fighter3;

		}

		system("pause");

	}

	

	else

	{

		std::cout << "The battle was hard fought but there can be no winner" << std::endl;

	}

	return Hero();

	return Hero();

}
main.cpp
#include <time.h>

#include <cstdlib>

#include "Game.h"



int main()

{

	srand(time(0));

	std::cout << "Hero fight game " << std::endl;

	system("pause");

	std::cout << "In these game you will be picking a team 'IronMan' or team 'CaptainAmerica' " << std::endl;

	system("pause");

	std::cout << "Once you pick your team pushing any nomal key will let you play all the way thouge into a winer or tie is made" << std::endl;

	system ("pause"); 

	

	

	

	Hero* IronMan = new Hero;

	IronMan->getName("Iron Man");



	Hero* CaptainAmerica = new Hero;

	CaptainAmerica->getName("CaptainAmerica");



	Hero* WarMachine = new Hero;

	WarMachine->getName("WarMachine");



	Hero* BlackPanther = new Hero;

	BlackPanther->getName("BlackPanther");



	Stack* Team1 = new Stack;

	Team1->Push(IronMan);

	Team1->Push(WarMachine);



	Stack* Team2 = new Stack;

	Team2->Push(CaptainAmerica);

	Team2->Push(BlackPanther);



	Game* g = new Game();

	g->Battle(IronMan, CaptainAmerica,WarMachine, BlackPanther);
	system("pause");

	

	

}

```