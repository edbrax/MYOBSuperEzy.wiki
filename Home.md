#Home - MYOBSuperEzy data formatting program.

Welcome to the MYOBSuperEzy wiki!

MYOBSuperEzy is a simple program designed to read standard MYOB tab-delimited output files and produce output files in the format required by the MLC SuperEzy system.

The program is written in C++ using the Qt framework and the Qt Creator IDE. It is largely a learning exercise to practice and investigate the Qt framework. The program is GUI-based. 
  
The program uses the standard Qt GUI method that generates main.cpp and mainwindow.cpp files. The main() function creates an instance of the Qt QApplication class and an instance of the MainWindow class. QApplication is part of the Qt library and is used as the overall container of the Qt framework-generated application. MainWindow is a subclass of QMainWindow and uses standard Qt framework GUI protocols to draw the application's main window on the screen. The actual screen rendering is controlled by another component of the Qt framework, the Ui::MainWIndow class, an instance of which (named ui) is stored as a private data member of the MainWindow class (see mainwindow.h).  
  
The MainWindow contains a number of buttons and a pair spin box controls for user input. Other buttons are used to generate the output files. The user needs to use the buttons to open the MYOB data files and set the Financial Year and Quarter before attempting to generate the output files.  
  
A number of additional classes have been created as part of the program architecture. These are described on later pages.





