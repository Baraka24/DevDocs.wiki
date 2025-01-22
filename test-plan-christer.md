# **Issue #1031 - Cypht Webmail Test Plan Summary**

## **Environment**  
| Environment Component      | Details                             |
|----------------------------|-------------------------------------|
| **PC**                     | Windows                             |

---

## **IMAP/SMTP**  

### **Verified**  

#### **Identity**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create Identity           | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Edit Identity             | ✅ Functional            | PC: Windows                       |                                               |
|  Add aliases               | ✅ Functional            | PC: Windows                       |                                               |
|  Delete aliases            | ✅ Functional            | PC: Windows                       |                                               |
|  Delete Identity           | ✅ Fully operational     | PC: Windows                       |                                               |

#### **Folders**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create folder             | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Rename folder             | ✅ Functional            | PC: Windows                       |                                               |
|  Delete folder             | ✅ Fully operational     | PC: Windows                       |                                               |

#### **Emails**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Send email (if identity exists)  | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Save draft                | ✅ Functional            | PC: Windows                       |                                               |
|  Receive emails            | ✅ Functional            | PC: Windows                       |                                               |
|  Mark as read              | ✅ Works as expected     | PC: Windows                       |                                               |
|  Forward email             | ❌ Not totally functional | PC: Windows                       | Concern: Forward email handling               |
|  Attachment handling       | ❌ Not totally functional | PC: Windows                       | Concern: Attachment handling                  |
|  Create folder             | ✅ Works as expected     | PC: Windows                       |                                               |
|  Add to block list         | ✅ Functional            | PC: Windows                       |                                               |

#### **Quota**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Add quota                 | ✅ Functional            | PC: Windows                       |                                               |
|  Edit quota                | ✅ Functional            | PC: Windows                       |                                               |
|  Quota in action           | ✅ Works as expected     | PC: Windows                       |                                               |

#### **Block List**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Access to Block List page | ❌ Issue: 500 Internal Server Error | PC: Windows                       | Concern: Block list page error               |

### **Concerns**
- **Forward email**: Not totally functional.
- **Attachment handling**: Not totally functional.
- **Access to Block List page**: Returns a "500 Internal Server Error" in logs.

### **Work Fine**
- Create Identity
- Edit Identity
- Add aliases
- Delete aliases
- Delete Identity
- Create folder
- Rename folder
- Delete folder
- Send email (if identity exists)
- Save draft
- Receive emails
- Mark as read
- Forward email (partially functional)
- Attachment handling (partially functional)
- Create folder
- Add to block list
- Quota

---

## **JMAP/SMTP**  

### **Verified**  

#### **Identity**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create Identity           | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Edit Identity             | ✅ Functional            | PC: Windows                       |                                               |
|  Add aliases               | ✅ Functional            | PC: Windows                       |                                               |
|  Delete aliases            | ✅ Functional            | PC: Windows                       |                                               |
|  Delete Identity           | ✅ Fully operational     | PC: Windows                       |                                               |

#### **Folders**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create folder             | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Rename folder             | ✅ Functional            | PC: Windows                       |                                               |
|  Delete folder             | ✅ Fully operational     | PC: Windows                       |                                               |

#### **Emails**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Send email (if identity exists)  | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Save draft                | ✅ Functional            | PC: Windows                       |                                               |
|  Receive emails            | ✅ Functional            | PC: Windows                       |                                               |
|  Mark as read              | ✅ Works as expected     | PC: Windows                       |                                               |
|  Forward email             | ❌ Not totally functional | PC: Windows                       | Concern: Forward email handling               |
|  Attachment handling       | ❌ Not totally functional | PC: Windows                       | Concern: Attachment handling                  |
|  Create folder             | ✅ Works as expected     | PC: Windows                       |                                               |
|  Add to block list         | ✅ Functional            | PC: Windows                       |                                               |

#### **Quota**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Add quota                 | ✅ Functional            | PC: Windows                       |                                               |
|  Edit quota                | ✅ Functional            | PC: Windows                       |                                               |
|  Quota in action           | ✅ Works as expected     | PC: Windows                       |                                               |

#### **Block List**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Access to Block List page | ❌ Issue: 500 Internal Server Error | PC: Windows                       | Concern: Block list page error               |

### **Concerns**
- **Forward email**: Not totally functional.
- **Attachment handling**: Not totally functional.
- **Access to Block List page**: Returns a "500 Internal Server Error" in logs.

### **Work Fine**
- Create Identity
- Edit Identity
- Add aliases
- Delete aliases
- Delete Identity
- Create folder
- Rename folder
- Delete folder
- Send email (if identity exists)
- Save draft
- Receive emails
- Mark as read
- Forward email (partially functional)
- Attachment handling (partially functional)
- Create folder
- Add to block list
- Quota

---

## **Notes**
Thank you to [TMail Flutter Pull Request #2315](https://github.com/linagora/tmail-flutter/pull/2315) for inspiration for the test plan.
