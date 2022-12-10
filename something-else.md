Welcome to the ZooApp wiki!
Overview: The platform this guide will focus on is ARkit. ARkit Lets users add 2D or 3D elements to a live view through their device's camera. This allows us to display 3D models as if they inhabit the real world, combining motion tracking and scene capture, advanced scene processing, and display conveniences to build an AR experience. The app we will be creating will explore plane detection, object placement, and AR experience generation. The app we are making is an app that lets us place virtual animals in an AR world create mini zoos and then reload these zoos for the creator to view. 

Photos of the app running and recorded clips 



Requirements: To work with ARkit you will need a mac, an iPhone capable of running ios 16, a USB to lightning cable cord, an ios account, and the most recent version of Xcode. The first thing you will need to do is enable developer mode on your iPhone so that you're able to download your app for testing and debugging. 
Open Settings
Select Privacy & security
Select developer mode
Flip Developer mode on
Your iPhone will then ask to restart. Once rebooted and unlocked your iPhone will pop up a message asking if you wish to turn on developer mode. Once selected you will now be allowed to add apps to your iPhone. There will be more steps to this but those come later.

Getting Started: 
Step 1: Create a new project in Xcode and select Augmented Reality App. This lets us get some starting tools

Step 2: When the app loads you can see that we have an ARview controller and ARview in our storyboard. Make sure that the ARview is connected to the pre-generated ARview variable. Make sure you have these three imports.
import UIKit
import RealityKit
import ARKit
 
Try running the app. The app might throw an error saying that there is no development team. Click on the error message and it will take you to where you can add your apple account as a developer. Then go back into settings under VPN & Device Management where you can trust developers. When all is done the app will run and you shouldn’t have to do this every time you load the app. When you run the app for the first time, it will ask you to allow it to access your camera, select yes. Move your camera around slowly, pointing the camera at flat surfaces, to detect a plane and see it place a gray cube onto the world! A good tip for testing this is to add the app to your phone, disconnect from the computer, and re-run the app on your phone. This will make it easier to detect planes and create an ARmap if you don’t have a long cord.

The first thing we should do is delete everything in viewDidLoad except for super.viewDidLoad()
 
override func viewDidLoad() {
super.viewDidLoad()
}

Also ensure that you have an @IBOutlet that is wired up to your ARView. You should have a variable that looks like this 

@IBOutlet var arView: ARView!
 
Step 3: The first thing we have to do is configure the world tracking and add it to our arView. We will create a function called setupARView() to handle this. This only needs to be done once when our view loads, so call the function in the viewDidLoad.. Copy the code below and place it in ViewController.
    override func viewDidLoad() {
        super.viewDidLoad()
        setupARView()
    }	
func setupARView(){
        arView.automaticallyConfigureSession = false
        let configuration = ARWorldTrackingConfiguration()
        configuration.planeDetection = .horizontal
        configuration.environmentTexturing = .automatic
        arView.session.run(configuration)
        arView.debugOptions = [.showFeaturePoints]
    }
 
 
This code gives plane detection to the app so that it can recognize horizontal surfaces in the real world. 
 
Step 4: So now we have an app that recognizes surfaces. Our next step is placing down models when the user taps. To do that we need to make a gesture recognizer to recognize when the user taps. To do this, add this code to viewDidLoad.
 
arView.addGestureRecognizer(UITapGestureRecognizer(target:self,action: #selector(handleTap(recognizer:))))
 
Then we can make the function that handles the tap. What we want to happen when we tap is to have an entity appear where we press our finger in the real world. To do this we are going to cast a ray from where we tap, and if this ray hits a surface, we want to place an entity there. 
 
@objc
    func handleTap(recognizer: UITapGestureRecognizer){
        let location = recognizer.location(in: arView)
        let results = arView.raycast(from: location, allowing: .estimatedPlane, alignment: .horizontal)
        if let firstResult = results.first{
            let anchor = ARAnchor(name: "Cube", transform: firstResult.worldTransform)
           arView.session.add(anchor: anchor)
        } else{
            print("Object Placement Failed")
        }
    }
 
 
Step 5: So all we did was add an anchor to our session, there isn’t actually any model being shown. We want an entity to be made whenever we add an anchor to our session. We can do this by creating an extension to ViewController, and creating a function called session that will be called whenever an anchor is added to our session. Add this extension
 
extension ViewController: ARSessionDelegate {
    func session(_ session: ARSession, didAdd anchors: [ARAnchor]) {
        for anchor in anchors{
            if let anchorName = anchor.name{
                placeObject(named: anchorName, for: anchor)
            }
        }
    }
}
 
This function loops through all the anchors in our session, and calls placeObject on them. Don’t forget to add this code to make the delegate work:
 
arView.session.delegate = self
 
 
The function placeObject will handle loading an entity onto the anchors. 
 
func placeObject(named entityName: String, for anchor: ARAnchor){
        let cube = MeshResource.generateBox(size: 0.3)
        let entity = ModelEntity(mesh: cube)
        let anchorEntity = AnchorEntity(anchor: anchor)
        anchorEntity.addChild(entity)
        arView.scene.addAnchor(anchorEntity)
    }
 
 
Step 6: 
Now that we can load objects onto a plane, let's make a way for us to place objects onto the plane.
First we will need a gesture recognizer to tell when we tap on the screen and where. 
 
Add this at the bottom of viewDidLoad
arView.addGestureRecognizer(UITapGestureRecognizer(target:self,action: #selector(handleTap(recognizer:))))
The handleTap lets us recognize when a location is selected on arView and takes an estimated guess as to where on a place you selected. If a result is found it then creates an anchor and adds an object to the anchor displaying it on the AR map and making it visible. If a result wasn’t found it prints to the terminal placement fails. This means you need to collect more data with the camera for it to place an object in the world. The arView.add just adds the recognizer to the arView. Go ahead and run the code to make sure it works.

Step 7:
We will now set up all of the buttons. If you try to drag a button onto the ArView, you will notice that it doesn’t let you. To allow us to drag buttons on to the ArView, we will have to edit the hierarchy.  Take a look at the screenshot below before starting, this is what it will look like at the end. First, delete ArView (not the ARViewScene) and add a View in its place. Drag in a new ArView (it is called RealityKit Ar View) underneath the View on the same level of Safe Area. Now add constraints to fit the ArView to the outside of the phone. The hierarchy should look like this

Now you can drag buttons onto the View. Add all of these Buttons. 


Make sure that all of the buttons are on the same level as the Ar View, but they have to be below the Ar View. Add constraints to the buttons so that it works on all screen sizes.
Then wire up the Buttons to the corresponding @IBOutlet.
    @IBOutlet weak var saveWorld: UIButton!
    @IBOutlet weak var loadWorld: UIButton!
    @IBOutlet weak var viewWorld: UIButton!
    @IBOutlet weak var resetWorld: UIButton!
 
Step 8: We will now implement saving your maps. These maps will be saved to the device and can be loaded even after the app has been closed. The way we save data to the device is using UserDefualts. We will make these saved maps accessible to the user through a table view. Add these four variables to the ViewController.
var name: String = ""
var mapData : [Data] = []
var nameData : [String] = []
var defaults = UserDefaults.standard
 
Name will hold the name of the save slot. MapData and NameData are arrays that will hold all of the saved Data during the runtime of the app. MapData will hold all of the map data for each of the maps that we save. NameData will hold all of the names of the saved slots. Defaults is a reference to UserDefaults.standard which gives us access to locally stored data. 
Next, create a @IBAction for the saveWorld button and call it saveButtonAction. This action will create a popup that will allow you to give your save slot a name.
@IBAction func saveButtonAction(_ sender: Any) {
        let alert = UIAlertController(
            title: "Enter Title",
            message: "Enter a Title for Your Zoo",
            preferredStyle: .alert
        )
        alert.addTextField { field in
            field.placeholder = "Name"
            field.returnKeyType = .continue
        }
        alert.addAction(UIAlertAction(title: "Cancel", style: .cancel, handler:nil))
        alert.addAction(UIAlertAction(title: "Continue", style: .default, handler: { _ in
            guard let name = alert.textFields![0].text, !name.isEmpty else{
                return
            }
            self.name = name
            self.saveWorldMap()
        }))
        present(alert, animated:true)
    }
Next, we have to implement saveWorldMap() that we called in the saveButtonAction. This function will get the current world map, archive it, and save it to UserDefaults. 
 func saveWorldMap(){
        arView.session.getCurrentWorldMap { (worldMap, error) in
            guard let worldMap = worldMap else {
                print("No map")
                return
            }
             do {
                let data = try NSKeyedArchiver.archivedData(withRootObject: worldMap, requiringSecureCoding: true)
                self.mapData.append(data)
                self.nameData.append(self.name)
                 self.defaults.set(self.mapData, forKey: "Maps")
                 self.defaults.set(self.nameData, forKey: "Names")
	  print("Saved Map as \(self.name) Successfully")
            } catch {
                fatalError("Can't save map: \(error.localizedDescription)")
            }
        }
    }

Try saving a map by placing down a cube, clicking “Save World”, typing in a name for the save slot, then clicking continue. Confirm that your map is getting saved by looking at the terminal and seeing this getting printed "Saved Map as \(self.name) Successfully").
Step 9: The next step is to create a table view that will hold the save slots. First, create a variable in ViewController called entries that will hold all of the save slots that will be shown in the table view.
var entries : [ZooLookup] = []
 
You should notice that entries have a special type of ZooLookup. This type holds the name and the data of a map. Let's create this data type. Add a new class called ZooLookup and add this code.
struct ZooLookup{
    var name: String
    var data: Data
    
    init(name:String, data: Data){
        self.name = name
        self.data = data
    }
}
Drag a Table View Controller onto your storyboard. Connect a segue from the Load World button to the Table View Controller, set it to “Present Modally”, and name the segue historySegue. Then in ViewController, add this code to handle the sending of the entries to the Table View Controller
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == "historySegue" {
            if let dest = segue.destination as? HistoryTableViewController {
                dest.entries = self.entries
                dest.historyDelegate = self
            }
        }
    }
 
Then add this line of code to the saveWorldMap above where you append data to mapData and self.name to nameData.
self.entries.append(ZooLookup(name:self.name, data: data))
Next create a HistoryTableViewController class that is of type UITableViewController. Set the Table View Controller class to HistoryTableViewController. Create a variable in HistoryTableViewController for all of the save slots.
class HistoryTableViewController: UITableViewController{
    var entries : [ZooLookup] = []
}
 
Place a label under Content and set its identifier to cellContent. Next, we will create a special cell called HistoryTableViewCell. Create a class called HistoryTableViewCell. Wire the cellContent label to the HistoryTableViewCell through an @IBOutlet. 
class HistoryTableViewCell : UITableViewCell{
    @IBOutlet weak var cellContent: UILabel!
}
Set the Table View Cell class to be HistoryTableViewCell, and set the identifier to cellId. Add the following code to HistoryTableViewController.
 
 var tableViewData: [(sectionHeader: String, entries: [ZooLookup])]?{
        didSet{
            DispatchQueue.main.async{
                self.tableView.reloadData()
            }
        }
    }
override func numberOfSections(in tableView: UITableView) -> Int {
        return 1
    }
override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return entries.count
    }
 
override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "cellId", for: indexPath) as! HistoryTableViewCell
        cell.cellContent?.text = entries[indexPath.row].name
        return cell
    }
 
 
 
Add this protocol. The protocol has a function selectEntry that will be called when the user clicks on a cell. 
 
protocol HistoryTableViewControllerDelegate{
    func selectEntry(entry: ZooLookup, index: Int)
}
 
Add this to HistoryTableViewController. This code will call the selectEntry function whenever a cell is selected. It will pass selectEntry the entry that was selected, and what row was selected. Then it will close the HistoryTableViewController.
var historyDelegate: HistoryTableViewControllerDelegate?
override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        if let del = self.historyDelegate{
            del.selectEntry(entry: entries[indexPath.row], index: indexPath.row)
        }
        self.dismiss(animated: true)
    }
 
Now lets implement the selectEntry function in ViewController
 
extension ViewController : HistoryTableViewControllerDelegate{
    func selectEntry(entry: ZooLookup, index: Int) {
        loadARView(data: entry.data, i: index)
    }
}
 
This code takes the entry that was passed from the HistoryTableViewController, then takes the data from the entry and passes it to loadARView. loadARView will unarchive the data that is passed in, then load the WorldMap from that data. Let's implement loadARView now. Add this code to the ViewController
 
    func loadARView(data: Data, i: Int){
        arView.scene.anchors.removeAll()
        let worldMap: ARWorldMap = {
            guard let data = try? data
                        else { fatalError("Map data should already be verified to exist before Load button is enabled.") }
                    do {
                        guard let worldMap = try NSKeyedUnarchiver.unarchivedObject(ofClass: ARWorldMap.self, from: data)
                            else { fatalError("No ARWorldMap in archive.") }
                        return worldMap
                    } catch {
                        fatalError("Can't unarchive ARWorldMap from file data: \(error)")
                    }
                }()
        let configuration = self.defaultConfiguration
        configuration.initialWorldMap = worldMap
        arView.session.run(configuration, options: [.resetTracking, .removeExistingAnchors])
    }
 
This code makes sure that all of the anchors are removed, then loads the WorldMap from the data, then it will configure a new session and set the WorldMap to the WorldMap we just loaded. This function uses a variable called defaultConfiguration that we have not implemented yet. This variable abstracts the configuration of the ARView. Let's add it now.
 
 var defaultConfiguration: ARWorldTrackingConfiguration {
        let configuration = ARWorldTrackingConfiguration()
        configuration.planeDetection = .horizontal
        configuration.environmentTexturing = .automatic
        return configuration
    }
 
Step 10: Saving and loading is now working great! But you might notice if you close the app and reopen it, all your save slots are gone. This is because the save slots are getting data from entries, but entries are getting initialized after every run of the app. To fix this, we will fill entries with all of our locally saved data when we load the app. Add this code to viewDidLoad do exactly that.
 
if(defaults.array(forKey: "Maps") != nil && defaults.array(forKey:"Names") != nil){
            mapData = defaults.array(forKey:"Maps") as! [Data]
            nameData = defaults.array(forKey:"Names") as! [String]
            if mapData.count != nameData.count{
                print("ERROR DATA COUNT != NAME COUNT")
            }
            else if mapData.count < 1{
                print("LIST TOO SMALL")
            }else{
                for i in 0...mapData.count - 1{
                    print(i)
                    entries.append(ZooLookup(name:nameData[i], data: mapData[i]))
                }
            }
        }
 
Step 11: Next, we want to be able to save to an existing save slot. The user will be able to do this by saving a world to a name that already exists. If you try to do that as of now, it will just make another save slot regardless of the name. To fix this, change the do-catch in the saveWorldMap function to this.
 
do {
                let data = try NSKeyedArchiver.archivedData(withRootObject: worldMap, requiringSecureCoding: true)
                var hasEntry = false
                 if self.entries.count > 0{
                     for i in 0...self.entries.count - 1{
                         if self.entries[i].name == self.name{
                             self.entries[i].data = data
                             self.mapData[i] = data
                             self.nameData[i] = self.name
                             hasEntry = true
                         }
                     }
                 }
                 if !hasEntry{
                     self.entries.append(ZooLookup(name:self.name, data: data))
                     self.mapData.append(data)
                     self.nameData.append(self.name)
                 }
                 self.defaults.set(self.mapData, forKey: "Maps")
                 self.defaults.set(self.nameData, forKey: "Names")
            } catch {
                fatalError("Can't save map: \(error.localizedDescription)")
            }
 
 
 
 
 
 
Step 12: We have saving, we have loading now let's add a way to delete worlds we save. Let’s start by adding a function to our extension for the HistoryTableViewControllerDelegate.
 
 func deleteData(index: Int){
        mapData.remove(at: index)
        nameData.remove(at: index)
        entries.remove(at:index)
        defaults.set(self.mapData, forKey: "Maps")
        defaults.set(self.nameData, forKey: "Names")
    }
 
This will take the index at which the data is stored and remove mapData, nameData, the entry, and take it out of the local files on your phone. We want to call this function from the TableViewController, so add this to the protocol HistoryTableViewControllerDelegate
 
func deleteData(index:Int)
 
Now that we have a function written to delete the data let's remove the cell as well in the history.
First, we add editingStyleForRowAt to change the style of the row, in this case removing it and returns .delete.
override func tableView(_ tableView: UITableView, editingStyleForRowAt indexPath: IndexPath)-> UITableViewCell.EditingStyle{
        return .delete
    }
Once .delete is returned the next function catches it and checks for .delete on a cell and if found will update the table, remove the entry from entries, call on our deleteData function, and remove the row.
    override func tableView(_ tableView: UITableView, commit editingStyle: UITableViewCell.EditingStyle, forRowAt indexPath: IndexPath){
        if editingStyle == .delete{
            tableView.beginUpdates()
            entries.remove(at: indexPath.row)
            if let del = self.historyDelegate{
                del.deleteData(index: indexPath.row)
            }
            tableView.deleteRows(at: [indexPath], with: .fade)
            tableView.endUpdates()
        }
    }
 
While we are on the topic of deleting worlds, let's also add a way to reset the current world we are working on. This is simple. We just have to write a @IBAction func that removes existing anchors and resets our tracking. Connect this @IBAction to the reset button.
 
@IBAction func resetButton(_sender: Any) {
        arView.session.run(defaultConfiguration, options: [.resetTracking, .removeExistingAnchors])
   }
 
Step 13: At this point, our app is fully functional. All we have to do is change the boring cubes to more interesting models. Find any models online that have the .usdz extension on them. Copy them into your project. Name the model something simple so that it is easier to reference in code. You can get the models we used for our project from our GitHub, there is a link down below. Once you have your models imported, replace the placeObject function with this new placeObject function.
func placeObject(named entityName: String, for anchor: ARAnchor){
        let url = URL(fileURLWithPath: Bundle.main.path(forResource:entityName, ofType: "usdz")!)
        if let entity = try? Entity.loadModel(contentsOf: url){
            let anchorEntity = AnchorEntity(anchor: anchor)
            anchorEntity.addChild(entity)
            newView.scene.addAnchor(anchorEntity)
            entity.playAnimation(entity.availableAnimations[0].repeat())
        }else{
            print("Couldn't find model")
        }
    }
 
Now create a variable that will hold the name of the file of the model that is currently selected. We set ours to be “alligator” because we have a model whose file name is alligator.usdz.
 
var animal = "alligator"
 
Next, we want the anchors that we create to be called the name of the model that we want to place on top of them. At this time they are all initialized to “Cube”. Change the name parameter in ARAnchor to be the animal variable.
 
let anchor = ARAnchor(name: animal, transform: firstResult.worldTransform)
 
 
 
Step 11: Now it is only going to place down models that animal is set to. Let's set up a way to change the animal variable so that we can place down different models. Go ahead and add a Picker View to the storyboard and then make an outlet for it in ViewController. Give it constraints so that it works for multiple screen sizes.
 
@IBOutlet weak var animalPicker: UIPickerView!
 
This will give us an easy way to select between virtual models. We can find plenty online so take your pick, otherwise, download the one we use from GitHub and add them to your asset folder.
 
Step 12: Let's set up the picker. Create this array to hold the data for the picker.
 
var pickerData: [String] = [String]()
 
Next in viewDidload, we will fill picker data with the names of all of our models. Connect the data and delegates to the animal picker, and make the background of the animalPicker clear.
 
pickerData = ["alligator", "elephant", "gorilla", "jaguar", "kangaroo", "snake", "tiger", "zebra", "emu"]
animalPicker.backgroundColor = .clear
 
This now gives the picker data for us to select options from, but we aren’t done yet, as it stands the picker won’t display anything, we need to extend the view controller to know how we want the picker to look.
 
extension ViewController: UIPickerViewDataSource, UIPickerViewDelegate{
    func numberOfComponents(in pickerView: UIPickerView) -> Int {
        return 1
    }
    
    func pickerView(_ pickerView: UIPickerView, numberOfRowsInComponent component: Int) -> Int {
        return self.pickerData.count
    }
    func pickerView(_ pickerView: UIPickerView, titleForRow row: Int, forComponent component: Int) -> String?
    {
        return self.pickerData[row]
    }
    func pickerView(_ pickerView: UIPickerView, didSelectRow row: Int, inComponent component: Int) {
        self.animal = self.pickerData[row]
    }
}
 
Then add this to viewDidLoad 
animalPicker.delegate = self
animalPicker.dataSource = self
Func numberOfComponents will set the number of columns we want, in this case, we don’t want to be able to select two animals at the same time. The next function checks the length of our pickerData array to tell how many rows need to be made. The next function then populates those rows with the information stored in pickerData, and then the last function changes the variable animal to match the row the picker is currently on. Go ahead and run our code and test placing different animals.
 
Step 13: At this point with all the buttons and the picker, the screen is a bit clustered and makes it hard to view your virtual zoo. So the next step is to add a way to hide all of this so that we can have a view and edit mode.
 
Let's make a variable to control when edit or view mode is enabled.
var editMode : Bool = true
Now let's make a function to hide the buttons and make them reappear when switching modes
@IBAction func viewWorldAction(_sender: Any) {
        S aveWorld.isHidden = editMode
        animalPicker.isHidden = editMode
        resetWorld.isHidden = editMode
        loadWorld.isHidden = editMode
        
        editMode = !editMode
        if editMode{
            viewWorld.setTitle("View", for: .normal)
        }else{
            viewWorld.setTitle("Edit", for: .normal)
        }
    }
This function waits for the view to be hit, once hit, it'll change all the buttons' status to hidden and change the text of view to edit, and change our variable editMode to false. Now if we want to go back to view mode we simply hit the edit button and it'll change the statuses again, the text back to view, and make edit mode true. We will want to add one line of code that makes viewWorld always visible.
 
Add this to viewDidLoad.
viewWorld.isHidden = false
Run the app once more and test if the button works and you're done. You have completed this tutorial on how to make a simple ARKit app.
Conclusions:
This app is z basic ARKit app that lets you place 3D objects into the ‘real’ world and view them. Save and create your own virtual zoos to view. There are a few different ways you can approaches you can take to developing an app same to this. One of those is using the reality composer that allows you to preload planes into the app so plane tracking wouldn’t be required as long as it was a room the developers previously scanned and had load onto the phone. You are also about to replace ARKIt using sceneKit as well. A feature we didn’t implement for storage but is possible is using firebase to store data rather than using local files. This would be nice as it would save the user space on their phone to create and load many worlds. These are just a few different things that could be done to make a similar app to this. Some resources we would recommend would be youtube for guides as there are many different ARKits apps we found in our research. We would also suggest using the apple development pages as they connect well as to what you should use next when making an app.
 
GitHub link: 
https://github.com/IanO12/ZooApp 
ARKit pages: https://developer.apple.com/documentation/arkit/verifying_device_support_and_user_permission 