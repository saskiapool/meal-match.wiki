## Assignment `byTagName`  

`function byTagName (node, tagName){`  
    `let found = [];`  
    `tagName = tagName.toUppercase();`  
 
`function validate (node){`  
  `for(let i = 0; i < childNodes.length; i++){`  
      `let child = node.childNodes[i];`  
      `if(child.nodeType == document.ELEMENT_NODE){`  
         `if(child.nodeName == tagName){`  
            `found.push(child);`  
         `}`  
      `validate (child);`  
         `}`  
     `}`  
   `}`  
   `validate(node);`  
   `return found;`  
   `}`  
`console.log (byTagName(document.body, 'span'));`  