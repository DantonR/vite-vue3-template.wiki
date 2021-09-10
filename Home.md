Welcome to the vite-vue3-template wiki!

# Layout

**Col**

`<%=display.Layout.Col()%>`

Col Example

```
                <%=display.Layout.Container()%>
                        <%=display.Layout.Col()%>
                            <td class="full-image" style="border-collapse: collapse; font-size: 0;">
                                <img src="<%=Master.Email.ImgUrl %>/email/images/2021/danton-test02.jpg" />
                            </td>
                        <%=display.Layout.Col(False)%>

                        <!-- col-2 -->
                        <%=display.Layout.Col()%>
                                    <td class="text" style="color: #333333; font-family: 'Roboto', Arial, sans-serif; font-size: 16px; line-height: 150%;">
                                        <%=display.Br(1)%>
                                        <%=display.Type.Heading("2xl lorem ipsum 32px", 2)%>
                                        Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.
                                    </td>
                        <%=display.Layout.Col(False)%>
                <%=display.Layout.Container(False)%>
```


### Tables

```HTML
<!-- Email Start -->
<table width="100%" align="center" cellpadding="0" cellspacing="0" border="0">
        <tr>
            <td align="center" style="background-color: #ffffff;">
                <table class="container" width="610" align="center" cellpadding="0" cellspacing="0" border="0" style="width: 610px;">

                </table>
            </td>
        </tr>
</table>
<!-- Email End -->
```

