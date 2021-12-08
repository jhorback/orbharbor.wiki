

![ui-concept](../images/ui-concept.png)


## Initial Notes 
`<harbor-layout>`

`<harbor-doc>`

.title 

.authoredOn 

.authoredBy 

.render() => base method 

.renderPage() 

.renderCard() 

.renderAside() 



## Harbor Doc Types 
Each doc type will have a "super" class and a directive to register the class with custom elements and anything else that is needed for the class... I.e. poem -> registers as a poem, a doc, and a custom element. 

 

 
```js
@harbor-poem("elderberry-wine") // adds the id to statics and registers the data 
class ElderberryWine extens HarborPoem { 

    static id: "elderberry-wine", 

    static data: { 

    title: "Elderberry Wine", 

    subTitle: "", 

    authordOn: "June 1994", 

    authoredBy: "John Horback",

}
```


## Folder Structure 
- Src
  - Harbor-app 
    - Harbor-app-layout 
    - Harbor-page-layout 
    - Harbor-sidebar 
    - Harbor-doc 
    - Harbor-album (doc subclass) 
    - Harbor-prose (doc subclass) 
    - Harbor-poem (doc-subclass) 
  - Albums 
    - (use album if there is to be a sub-class 
    - Harbor-atlas-atlantis-album 
    - Harbor-a-bacchus-christmas-album/ 
    - Harbor----album/doc 
  - Prose – a list of writing/poetry 
    - Harbor-atlas-atlantis-prose/doc 
    - Harbor-blue-flower-notebook-prose/doc 
  - Poems – single poems 

 
## Routing
Home route "/" routes to the main app layout. 

/page-route/sidebar-route 

@document("element-name", "route-name"); 


## Sidebar
The sidebar should be relative to the content 

 

On the home page the sidebar could rotate between the "fives" writing/poetry. 

On an album the sidebar can show lyrics of a song when selected 

On a prose/poetry document the sidebar could show any albums that may be relevant to the album itself. 