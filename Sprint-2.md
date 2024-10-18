
### MVVM Architecture

**What is the MVVM architecture in iOS?**

Model-View-ViewModel (MVVM) is an architectural pattern widely used in iOS app development to create clean, maintainable, and testable code. MVVM separates an app’s user interface (View) from the underlying data (Model) and introduces an intermediary component called ViewModel to manage the presentation logic. Its main parts are: 

- View: It only performs things related to UI — Show/get information. Part of the view layer. It includes UI components such as buttons, labels, text fields, and views.

- View Model: It receives information from VC, handles all this information, and sends it back to VC.
- Model: This is only your model, nothing much here. It’s the same model as in MVC. It is used by VM and updates whenever VM sends new updates.

![1_mLCBJZmn9xXjGs-RmEU2hQ](https://github.com/user-attachments/assets/7538c931-7a4b-4802-bfd8-ac691dce8145)

The following components diagram shows an overview of the Swift architecture and its use of the MVVM architectural pattern.


### Design Patterns

#### 1. Singleton Pattern

Singleton is a creational design pattern that lets you ensure that a class has only one instance, while providing a global access point to this instance. We decided to apply it on The RequestService class in RequestService.swift as it is a common  pattern for amanaging API requests. 

```swift
class RequestService {
    static let shared = RequestService()
    
    let apiEndpoint = APIConfig.apiEndpoint
    let apiKey = APIConfig.apiKey
    private init() {}
}

```

#### 2. Observer Pattern
Observer is a behavioral design pattern that lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing. This is implemented through SwiftUI's @State and @Binding property wrappers, which allow views to react to changes in data.

#### 3. Facade Pattern

The Facade pattern is a structural design pattern that provides a simplified interface to a library, a framework, or any other complex set of classes. We decided to use it in the Auth0.webAuth() method in LoginView.swift as it acts as a facade, simplifying the complex authentication process. For example, in LoginView.swift the use of Auth0.webAuth().start { result in ... }, acts as the Facade to the underlying authentication process that has many more steps (edirecting the user to a login page, handling OAuth protocols, token management)

```swift
func authenticate() {
        Auth0
            .webAuth()
            .start { result in
                switch result {
                case .failure(let error):
                    print("Failed with: \(error)")
                case .success(let credentials):
                    self.isAuthenticated = true
                    self.userProfile = Profile.from(credentials.idToken)
                    print("User profile: \(self.userProfile)")
                }
            }
    

```

#### 4. Factory Method Pattern

The Factory Method is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created. We decided to use it on the Profile as Profile.from(_ idToken: String) static method creating a Profile instance from a JWT token.

```swift
static func from(_ idToken: String) -> Self {
    guard
      let jwt = try? decode(jwt: idToken),
      let id = jwt.subject,
      let name = jwt.claim(name: "name").string,
      let email = jwt.claim(name: "email").string,
      let emailVerified = jwt.claim(name: "email_verified").boolean,
      let picture = jwt.claim(name: "picture").string,
      let updatedAt = jwt.claim(name: "updated_at").string
    else {
      return .empty
    }
```

#### 5. Builder Pattern

The Builder is a creational design pattern that constructs complex objects step by step. Naturally, in the case of Swift, its syntax for building UIs leverages the builder pattern. The body property within views constructs the UI by combining and configuring various view elements. For example, in the HomeView.swift:

```swift
var body: some View {
    TabView {
        // Home Tab
        NavigationView {
            VStack {
                // Logo e imagen de perfil
                HStack {
                    Image("logoBigger") // Logo personalizado
                        .resizable()
                        .frame(width: 50, height: 50)
                    Spacer()
                    AsyncImage(url: URL(string: userProfile.picture)) { image in
                        image
                            .resizable()
                            .frame(width: 40, height: 40)
                            .clipShape(Circle())
                    } placeholder: {
                        Image(systemName: "person.circle.fill")
                            .resizable()
                            .frame(width: 40, height: 40)
                            .clipShape(Circle())
                    }
                }
            }
        }
    }
}

```

### Tactics

1. Optional handling: In Swift, we implemented optional handling to manage cases where data might be missing. In CameraView.swift, if let uiImage = info[.originalImage] as? UIImage checks if an image was actually captured before proceeding. This works similar to exception handling.

```swift

if let uiImage = info[.originalImage] as? UIImage {
                parent.image = uiImage
                
                // Procesar la imagen aquí (base64 y requests)
                func convertImageToBase64String(img: UIImage) -> String {
                    return img.jpegData(compressionQuality: 1)?.base64EncodedString() ?? ""
                }
```

2. Handling of asynchronous requests: On the camera view, we used DispatchGroup to manage multiple asynchronous API requests. dispatchGroup.enter(), dispatchGroup.leave(), and dispatchGroup.notify are used to track the completion of each request and execute code after all requests finish. So it completes correctly a request before doing another.

```swift

let dispatchGroup = DispatchGroup()

                // Tipo de basura
                let promptTrashType = "Answer for the image: Which of these types of trash is the user taking the picture holding?: \(trashTypesString). Answer only with the type."

                // Primer request
                dispatchGroup.enter()
                RequestService().sendRequest(prompt: promptTrashType, photoBase64: photoBase64) { response in
                    DispatchQueue.main.async {
                        responseTextTrash = response ?? "No response"
                        dispatchGroup.leave()
                    }
                }
```



