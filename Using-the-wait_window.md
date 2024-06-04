Wait window will not close upon stopping all widgets in that frame. You must use destroy on the frame in order to proceed past the wait window

self.frame2.wait_window()
 print("Mini-event loop finished!")
 return entry.get()

        def clearFrames():

            for widget in self.frame2.winfo_children():
                widget.destroy()

This function below did allow the program to move on past the wait_window but was not able to grab the text from the entry widget.
     def clearFrames(entry):

            self.frame2.destroy()
            return entry
            # for widget in self.frame2.winfo_children():
            #     widget.destroy()