When doing read operations with folders, albums and nodes, OAuth authentication is not required (Anonymous will work fine).

Nodes are the generic term for folders and albums.  You can access nodes directly through the API or alternatively use more specific APIs for folders and albums.  The 2 mechanisms are equivalent though the APIs are slightly different.

# Folders
Folders are accessed by passing in a user, either the user nickname string or a User object, as well as the path to a folder.  Passing in null will give you the root folder for the account.  When passing in a string use the '/' between folders.

**Example**: To get the 'Heroes' folder located as a child of the 'SmugMug' folder, make a call as follows:

`Folder folder = await api.GetFolder("cmac", "SmugMug/Heroes");`

# Albums
Albums are containers for image files.  For a given user you can enumerate all albums in the account:

`List<Album> albums = await api.GetAlbums(user);`

You can also access an album directly by using it's NodeId property:

`Album album = await api.GetAlbum("SJT3DX");`


# Nodes
Instead of working with Folders and Albums, you can use a single set of 'Node' APIs and differentiate the returned objects by using the Type property.

A given node can be retrieved by using its NodeId:
  
`Node node = await api.GetNode("XWx8t");`

From a given node, you can enumerate the children of that node, whether Folders or Albums.

`List<Node> childNodes = await api.GetChildNodes(node);`

# Sample
Both the [Folders sample](https://github.com/justmarks/SmugMug.NET.v2/blob/master/SmugMug.NET.Samples/FoldersSample.cs) and the [Nodes sample](https://github.com/justmarks/SmugMug.NET.v2/blob/master/SmugMug.NET.Samples/NodesSample.cs) are checked into the [samples directory](https://github.com/justmarks/SmugMug.NET.v2/tree/master/SmugMug.NET.Samples) of the project. 

Be sure to specify your key and secret in [app.config](https://github.com/justmarks/SmugMug.NET.v2/blob/master/SmugMug.NET.Samples/App.config)