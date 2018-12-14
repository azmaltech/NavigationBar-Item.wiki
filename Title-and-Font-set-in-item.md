       
   let newBackButton = UIBarButtonItem(title: "Back", style: UIBarButtonItem.Style.plain, target: self, action: #selector(backBtnAction))

        newBackButton.setTitleTextAttributes([NSAttributedString.Key.font: UIFont(name: "Arial", size: self.view.frame.width / 25)!], for: UIControl.State.normal)