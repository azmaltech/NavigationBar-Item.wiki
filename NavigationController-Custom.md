// in viewDidLoad

  navigationController?.navigationBar.isTranslucent = false
        
        
        let titleLabel = UILabel(frame: CGRect(x: 0, y: 0, width: view.frame.width - 32, height: view.frame.height))
        titleLabel.text = "   WhiteBazar"
        titleLabel.textColor = .white
        titleLabel.font = UIFont.systemFont(ofSize: 18)
        navigationItem.titleView = titleLabel
        
        
        setupNavBarButtons()

// out viewDidlaod

   func setupNavBarButtons() {
        
        let categoryImage = UIImage(named: "categoryCopy")
        
        let searchImage = UIImage(named: "searchCopy")
        let userImage = UIImage(named: "userCopy")
        let cartImage = UIImage(named: "cart")
        let detailsImage = UIImage(named: "detailsCopy")
        
        
        
        let categoryBtn = UIButton()
        categoryBtn.setImage(categoryImage, for: UIControlState.normal)
        categoryBtn.addTarget(self, action: #selector(targetWhiteBazar), for: UIControlEvents.touchUpInside)
        categoryBtn.frame = CGRect(x: 0, y: 0, width: 30, height: 30)
       
        let categoryBarBtn = UIBarButtonItem(customView: categoryBtn)
       
        
        let searchBtn = UIButton()
        searchBtn.setImage(searchImage, for: UIControlState.normal)
        searchBtn.addTarget(self, action: #selector(targetSearch), for: UIControlEvents.touchUpInside)
        searchBtn.frame = CGRect(x: 0, y: 0, width: 30, height: 30)
       
        let searchBarBtn = UIBarButtonItem(customView: searchBtn)
        
        let userBtn = UIButton()
        userBtn.setImage(userImage, for: UIControlState.normal)
        userBtn.addTarget(self, action: #selector(targetUser), for: UIControlEvents.touchUpInside)
        
        userBtn.frame = CGRect(x: 0, y: 0, width: 30, height: 30)
        let cartBarBtn = UIBarButtonItem(customView: userBtn)
        
        let cartBtn = UIButton()
        cartBtn.setImage(cartImage, for: UIControlState.normal)
        cartBtn.addTarget(self, action: #selector(targetCart), for: UIControlEvents.touchUpInside)
        
        cartBtn.frame = CGRect(x: 0, y: 0, width: 30, height: 30)
        let userBarBtn = UIBarButtonItem(customView: cartBtn)
        
        let detailsBtn = UIButton()
        detailsBtn.setImage(detailsImage, for: UIControlState.normal)
        detailsBtn.addTarget(self, action: #selector(handleMore), for: UIControlEvents.touchUpInside)
      
        detailsBtn.frame = CGRect(x: 0, y: 0, width: 30, height: 30)
        
        let detailsBarBtn = UIBarButtonItem(customView: detailsBtn)
        
        let fixedSpace:UIBarButtonItem = UIBarButtonItem(barButtonSystemItem: UIBarButtonSystemItem.fixedSpace, target: nil, action: nil)
        fixedSpace.width = -10.0
        
       
        
        self.navigationItem.setLeftBarButtonItems([categoryBarBtn], animated: true)
        self.navigationItem.setRightBarButtonItems([fixedSpace, detailsBarBtn,  userBarBtn, cartBarBtn, searchBarBtn], animated: true)
        
        
        }


func targetCart() {
        
        let viewController = ViewController5()
        self.navigationController?.pushViewController(viewController, animated: true)
    }
    