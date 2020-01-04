# StdDraw Additions.
***
## Since we wanted to use the StdDraw class we needed to make some additions, those are the methods we add/modified.
### private static JMenuBar createMenuBar() : Modified 
* this method creates the JMenuBar and return it the the caller, we added some JmenuItems for the building of the menu.\
* in addition for each JMenuItem we added ActionLisntener to be the current object.
### public void actionPerformed(ActionEvent e) : Modified 
* this method is in charge of preforming the action of the chosen menu item 
* each menu item got different treatment:
1) isConnected ?? - using Graph_Algo.isConnected() method and show the result in JOptionPane.showMessageDialog window.
2) shortestPathDist - recive input from user for src vertex and dest vertex using 