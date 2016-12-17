    //in "extensions/ComponentExtension.cs"
    public static class ComponentExtension
    {
        public static void MethodA(this Component that)
        {
            return that.WithComponent<ComponentExtensionController>().MethodA();
        }

        public static void MethodB(this Component that)
        {
            return that.WithComponent<ComponentExtensionController>().MethodB();
        }
    }

***

    //in "components/ComponentExtensionController.cs"
    public class ComponentExtensionController
    {
        public void MethodA()
        {
            // do method A
        }

        public void MethodA()
        {
            // do method B
        }
    }