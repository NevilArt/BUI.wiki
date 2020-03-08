Dialog classs is an bpy.types.Operator sub class and need to register with bpy.utils.register_class()

    from bui import Dialog
    
    class BUI_OT_Dialog(Dialog):
        bl_idname = "bui.dialog"
        bl_label = "BUI Dialog"
    
        def setup(self):
            """ calls once on create """
    
    bpy.utils.register_class(BUI_OT_Dialog)

Dialog has all [Public Parameters](https://github.com/NevilArt/BUI/wiki/Public-Parameters)
and ...