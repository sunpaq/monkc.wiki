The Monk-C object is a chain of objects
linked by their obj->super pointer

For example:
  ColorBoard  Board  Plate  Rect  Node (class)
  colorboard->board->plate->rect->node (object)

if you **new(ColorBoard)** you will get a chain start from colorboard
end at node. each one of them hold their data and methods list
you can access board's data easily at apple object just use:

**obj->super->height** 

at apple object. but how about access the data in empire ?
like this ?

**obj->super->super->super->super->children**

no, this solution is fast but ugly.
the core problem is how to locate the right object pointer
for a certain class on the upper side of inherit chain.

Monk-C recommend use an "findClassname" anchor method to
get the right object pointer of that class.

``monkc(Node);``
    ``MCArray* children;``
``end(Node);``

``method(Node, Node*, findNode, xxx);``
``---``
``method(Node, Node*, findNode, xxx)``
``{``
    ``return obj;``
``}``
``----------------------------------------``
``monkc(ColorBoard);``
    ``Node* NodeRef;``
``end(ColorBoard);``
``---``
``initer(ColorBoard)``
``{``
    ``obj->super = new(Board);``
    ``//cache the pointer by assign it to an local variable member``
    ``obj->NodeRef = ff(obj, findNode, nil);``
    ``return obj;``
``}``

``method(ColorBoard, void, draw, xxx)``
``{``
    ``MCArray* array = NodeRef->children;``
    ``int i;``
    ``for(i=0; i<array->count; i++) {``
       ``Node* child = ff(array, getItemByIndex, i);``
       ``call(child, Node, fillrect, nil);``
    ``}``
``}``

