### Hi there! I'm Lynx!

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=riigess.riigess)

### A little more about me...
```swift
enum PlatformPreference: String {
    case Desktop = "Desktop"
    case Mobile = "Mobile"
    case ALL = "ALL"
}

enum PlatformChooser: String {
    case Mac = "Darwin"
    case Linux = "Linux" // 🐧
    //case Windows = "NT"
}

extension String {
    func fromBase64() -> String? {
        guard let data = Data(base64Encoded: self) else {
            return nil
        }
        return String(data: data, encoding: .utf8)
    }
}

enum DevOpsTools {
    case AWS, Azure, DigitalOcean, GCP
    case Docker, containerd, Colima, Apple_Container
    case k8s, k3s
}

struct SoftwareEngineer {
    let name = "Lynx"
    let preferredProgammingLanguages = [ "Python", "Kotlin", "Swift" ] //I'm open to learning others, depending on the job or role
    let developmentPreference:PlatformPreference = .ALL
    let platformDevPreference:[PlatformChooser] = [ .Mac, .Linux]
    let tools:String = String("WyJWU0NvZGl1bSIsICJYY29kZSIsICJEb2NrZXIiXQ==").fromBase64()!
    // tools = "[\"VSCodium\", \"Xcode\", \"Docker\"]"

    let devOpsToolsUsed:DevOpsTools = [.AWS, .Azure, .DigitalOcean, .GCP, .Docker, .Apple_Container, .Colima]
}

let swe_self = SoftwareEngineer()
print("Hello! I'm \(swe_self.name)!")
print("I'm learning C and C++, focusing on working with Python and Swift currently.")
print("I currently use \(swe_self.tools), and would love to find new tools to use.") 
```
