    func backBtn() -> UIButton{
        
        let btn = UIButton(type: .custom)
//        if  DeviceType.isiPhone4OrLess  || DeviceType.isIPhone5IPhone5sIPhone5cIphoneSE ||   DeviceType.isIPhone6Iphone6sIphone7Iphone8 || DeviceType.isIPhone6PlusIphone6sPlusIphone7plusIphone8plus || DeviceType.isIPhoneXandIPhoneXs ||  DeviceType.isiPhoneXRAndIphoneXsMax {
//
//            btn.contentEdgeInsets = UIEdgeInsets(top: 0, left: -20, bottom: 5, right: 0)
//        }else{
//           // btn.contentEdgeInsets = UIEdgeInsets(top: 0, left: 0, bottom: 0, right: 0)
//
//        }
        //btn.sizeToFit()
       
        btn.setImage(UIImage(named: "backBtnWithIcon"), for: .normal)
        btn.backgroundColor = .white
       // btn.imageView?.contentMode = .scaleAspectFit
        btn.addTarget(self, action: #selector(navBackBtnBtnAction), for: .touchUpInside)
        return btn
    }




        let menuBarItem = UIBarButtonItem(customView: backBtn())
        let currWidth = menuBarItem.customView?.widthAnchor.constraint(equalToConstant: 60)
        currWidth?.isActive = true
        let currHeight = menuBarItem.customView?.heightAnchor.constraint(equalToConstant: 250)
        currHeight?.isActive = true
        
        self.navigationItem.leftBarButtonItem = menuBarItem
