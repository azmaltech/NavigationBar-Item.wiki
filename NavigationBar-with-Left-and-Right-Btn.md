// Modify AppDelegate.swift
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
  
  var window: UIWindow?
  
  
  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    
    
     window = UIWindow(frame: UIScreen.mainScreen().bounds)
    
    
    window?.makeKeyAndVisible()
   
    
    let controller = ViewController()
    
    
  
    let navigationController = UINavigationController(rootViewController: controller)
    
    window?.rootViewController = navigationController
    
    // Navigation color
    UINavigationBar.appearance().barTintColor = UIColor.darkGray
    
    // Navigation TitleText color
    UINavigationBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
     
 
    
    // for apps own bars color
 // select "Info.plist" in "project Navigator" add "View controller-based status bar appearance". Next select "Value" to "NO"  
    application.statusBarStyle = .lightContent
    
    // Override point for customization after application launch.
    return true
  }
  
}



// 2 Modify ViewController.swift
import UIKit

class ViewController: UIViewController{

  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    self.view.backgroundColor = UIColor.yellow
   
    
    
    // let myRightBarButtonItem = UIBarButtonItem(title: "Done", style: .plain, target: self, action: nil)
    let myRightBarButtonItem = UIBarButtonItem(barButtonSystemItem: .done, target: self, action: nil)
    self.navigationItem.rightBarButtonItem = myRightBarButtonItem
    myRightBarButtonItem.tintColor = UIColor.red
    

 // for image

 // let leftImage = UIImage(named: "cat")?.withRenderingMode(.alwaysOriginal)
        let leftBarBtnItem = UIBarButtonItem(image: leftImage, style: .plain, target: self, action: #selector(leftBarBtnClick))
    
    let myLeftBarButtonItem = UIBarButtonItem(title: "Contact", style: .plain, target: self, action: nil)
    navigationItem.leftBarButtonItem = myLeftBarButtonItem    
}
}