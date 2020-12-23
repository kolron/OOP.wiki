This class creates a loginScreen the prompts the user for Level and ID.
Using JFrame and ActionListener, we create a loginScreen with the following fields:
1. Three JLabel, one for the indication of where to enter Level, another for the indication of where to enter the ID and another that displays Errors should they arise.
2. Two JTextArea, one where the user enters the level and another where the user enters the ID.
3. A JButton with the Enter text that once clicked, checks if the input is valid, Parses the String level as int, and puts both into a Credentials object. sends a signal to the run method which wakes it up and closes the window if everything is valid.
