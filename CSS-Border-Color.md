The default CSS `border-style` for HTML buttons is `outset`. This means that if you try to set the `border-width` and `border-color`, the result may not be what is desired. In order to color all sides of the border the same, `border-style` must be set to `solid`.

    .zoom {
      border-width: 10px 0px 10px 0px;
      background: blue;
      border-color: green;
    }
### 
    <button class="zoom"> test </button>
###
will result in:

![](https://raw.githubusercontent.com/TJAppsLab/knowledge_base/master/outset.png)

while adding `border-style: solid` becomes:

![](https://raw.githubusercontent.com/TJAppsLab/knowledge_base/master/solid.png)