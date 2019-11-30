    override func viewDidLoad() {
        super.viewDidLoad()
        print("view did load")

             let profileBtn: UIButton = UIButton.init(type: .custom)
        
        if let savedUser = UserDefaults.standard.object(forKey: "currentUser") as? Data {
            let decoder = JSONDecoder()
            if let loadedUser = try? decoder.decode(UserInfo.self, from: savedUser) {
                print(loadedUser.firstName)
                guard let profileURL = URL(string: "\(Links.smallImage)\(loadedUser.photo ?? "")") else {return}
                getImageFromUrl(from: profileURL) { (data, response, error) in
                    
                    guard let getData = data else {return}
                    

                
                    DispatchQueue.main.async {


                        profileBtn.setBackgroundImage(UIImage(data: getData), for: .normal)
                    }
                }

            }
        }


        
        //navigationButtonCustom.imageEdgeInsets = UIEdgeInsets(top: 0, left: 0, bottom: 0, right: -50)
        //navigationButtonCustom.contentEdgeInsets = UIEdgeInsets(top: 0, left: 0, bottom: 0, right: -50)

        
            var searchImage = UIImage(named: "searchA")!
         //   var profileImage = UIImage(named: "profileA")!
            var settingImage = UIImage(named: "settingA")!


            let searchBtn: UIButton = UIButton.init(type: .custom)
            searchBtn.setBackgroundImage(searchImage, for: .normal)
            searchBtn.translatesAutoresizingMaskIntoConstraints = false
            searchBtn.addTarget(self, action:  #selector(searchButtonTap), for: .touchUpInside)
             let searchBarBtn = UIBarButtonItem(customView: searchBtn)

            let settingBtn: UIButton = UIButton.init(type: .custom)
            settingBtn.setBackgroundImage(settingImage, for: .normal)
            settingBtn.translatesAutoresizingMaskIntoConstraints = false
            settingBtn.addTarget(self, action:  #selector(settingButtonTap), for: .touchUpInside)
           let settingBarBtn = UIBarButtonItem(customView: settingBtn)



           
          //  profileBtn.setImage(profileImage, for: .normal)
               profileBtn.layer.cornerRadius = 10
               profileBtn.layer.borderWidth = 1
               profileBtn.layer.borderColor = UIColor.clear.cgColor
              profileBtn.layer.masksToBounds = true
        
            profileBtn.translatesAutoresizingMaskIntoConstraints = false
            profileBtn.addTarget(self, action:  #selector(profileButtonTap), for: .touchUpInside)
            let profileBarBtn = UIBarButtonItem(customView: profileBtn)


            var fixedSpaceOne = UIBarButtonItem(barButtonSystemItem: UIBarButtonItem.SystemItem.fixedSpace, target: nil, action: nil)
             fixedSpaceOne.width = 15.0
            
            var fixedSpaceTwo = UIBarButtonItem(barButtonSystemItem: UIBarButtonItem.SystemItem.fixedSpace, target: nil, action: nil)
            fixedSpaceTwo.width = 15.0


          var negativeSpace:UIBarButtonItem = UIBarButtonItem(barButtonSystemItem: UIBarButtonItem.SystemItem.fixedSpace, target: nil, action: nil)
             negativeSpace.width = -10.0

        //    self.navigationItem.setRightBarButtonItems([negativeSpace, settingBarBtn, fixedSpace, profileBarBtn,  searchBarBtn], animated: false)


           self.navigationItem.setRightBarButtonItems([negativeSpace, settingBarBtn, fixedSpaceOne,  profileBarBtn, fixedSpaceTwo, searchBarBtn], animated: false)

                    settingBtn.widthAnchor.constraint(equalToConstant: 20).isActive = true
                    settingBtn.heightAnchor.constraint(equalToConstant: 20).isActive = true
            
                    profileBtn.widthAnchor.constraint(equalToConstant: 20).isActive = true
                    profileBtn.heightAnchor.constraint(equalToConstant: 20).isActive = true
            
                    searchBtn.widthAnchor.constraint(equalToConstant: 25).isActive = true
                    searchBtn.heightAnchor.constraint(equalToConstant: 25).isActive = true

    }
    
    
    @objc func settingButtonTap(sender: AnyObject){
           let vc = UIStoryboard(name: "UserSettings", bundle: nil).instantiateViewController(withIdentifier: "UserSettingViewController") as! UserSettingViewController
                //        vc.modalPresentationStyle = .overFullScreen
               
       
                self.navigationController?.isNavigationBarHidden = false
                self.navigationController?.pushViewController(vc, animated: true)
    }

    @objc func searchButtonTap(sender: AnyObject){
        let vc = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: "resultsTableViewController") as! ResultsTableViewController
        self.navigationController?.isNavigationBarHidden = false
        self.navigationController?.pushViewController(vc, animated: true)
    }

    
    @objc func profileButtonTap(sender: AnyObject){
        let vc = UIStoryboard(name: "Profile", bundle: nil).instantiateViewController(withIdentifier: "ProfileViewController") as! ProfileViewController
        self.navigationController?.isNavigationBarHidden = false
        self.navigationController?.pushViewController(vc, animated: true)
    }
