# StdDraw Additions.
***
## Since we wanted to use the StdDraw class we needed to make some additions, those are the methods we add/modified.
### private static JMenuBar createMenuBar() : Modified 
* This method creates the JMenuBar and return it the the caller, we added some JmenuItems for the building of the menu.\
* In addition for each JMenuItem we added ActionLisntener to be the current object.
### public void actionPerformed(ActionEvent e) : Modified 
* This method is in charge of preforming the action of the chosen menu item 
* Each menu item got different treatment:
1) **isConnected ??** - using Graph_Algo.isConnected() method and show the result in JOptionPane.showMessageDialog window.
2) **shortestPathDist** - recive input from user for src vertex and dest vertex using JOptionPane.showConfirmDialog window, and then using Graph_Algo.shortestPathDist(src, dest) method to show the results to the user. 
3) **shortestPath** - recive input from user for src vertex and dest vertex using JOptionPane.showConfirmDialog window, and then using Graph_Algo.shortestPath(src, dest) method to show the results to the user.
4) **TSP** - recive a list of vertices as input from user  using JOptionPane.showConfirmDialog window, and then using Graph_Algo.TSP(list<Integer> targets) method to show the results to the user.
5) **Load** - open a JFileChooser for the user to choose the graph to load, converting the file to graph object using  dederializable finally call drawGraph(g) with g as the file we seserialize.
6) **Save** - recive from the user a name for the graph to be showen as the file name using JOptionPane.showConfirmDialog, and then using serilaziable to save the file.
### public static void drawGraph(graph G) : Added 
simple method to draw a given graph on current window using StdDraw functions.
### private static Range findRx(graph g): Added
this method iterate over all vertices in current graph to find min and max of x values for correct scaling of the window.
### private static Range findRy(graph g): Added
this method iterate over all vertices in current graph to find min and max of y values for correct scaling of the window.




