# Q001 - Adding an edge by code, between to existent nodes, to the graph editor without having to reload layout ?

On former versions one was able to add an edge between two nodes, in code. Now it seems that the editor is only dealing with drag between nodes approach. Is there any proper way to add edges programaticaly?
I used this :
`Microsoft.Msagl.Drawing.IViewerEdge dEdge = (fGViewer as IViewer).CreateEdge(nodeFound.Node, node1);  `

`this.fGViewer.AddEdge(dEdge, false);  `

