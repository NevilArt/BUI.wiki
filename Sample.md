

    import bpy
    from bui import Dialog, Button

    class BUI_OT_Test(Dialog):
        bl_idname = "bui.test"
        bl_label = "BUI Test"

        def setup(self):
            self.pos.set(300,300)
            self.size.set(300,300)

            self.btn1 = Button(20,20,80,20,self)
            self.btn1.onclick = self.btn1_pressed
            self.controllers.append(self.btn1)

        def btn_pressed(self):
            print("button clicked")

    if __name__ == '__main__':
        bpy.utils.register_class(BUI_OT_Test)