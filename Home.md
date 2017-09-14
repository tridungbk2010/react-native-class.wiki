Welcome to the react-native-class wiki!

## Lesson2:
1. props ( this.props)
là Object chứa các thuộc tính của 1 component, 
Ví dụ: ta có component Button thì props của Button sẽ là 
{
  title:<String>,
  color:<String>,
  width: <Number>
  onPress: <function>
}
trong component đó thì truy cập các props ta dùng:`this.props.[prop_name]`
Khởi tạo 1 component để dùng: <Button title = "Click Me!" onPress = {() => {handleSmt}} />

Components can be configured upon instantiation by passing properties to the constructor - these properties are called props. props may be accessed from within the component's methods as this.props, in order to alter how the component is rendered and/or how it behaves. However, props must not be altered from within the component's methods.
A parent element may alter a child element's props at any time. The child element will generally re-render itself to reflect its new configuration parameters. A child component may decide not to re-render itself even though its configuration has changed, as determined by shouldComponentUpdate() (more on this in the Component Lifecycle API section).
