# Container Orchestration Foundations: Kubernetes & Helm

Before deploying production-grade services, it is important to understand how container orchestration works.

This module introduces Kubernetes and Helm as the standard tools for managing containerized applications at scale.

The goal is to understand *how systems are deployed, configured, and managed*, and to gain hands-on experience using real-world labs.

---

### ⏳ Timeline  
Estimated Duration: 2 Days  

**Day 0.5 – Theory & Concepts**  
- Kubernetes core architecture    
- Helm fundamentals and packaging
- Introduction to GitOps

**Day 1.5 – Hands-On Labs**  
- Kubernetes practical labs  
- Helm chart deployment  
- Debugging and inspection
- K8s & Openshift Concepts  

---

### 📚 Resources  
Use the resources below as your primary reference:

- [Kubernetes Documentation](https://kubernetes.io/docs/)  
- [Helm Documentation](https://helm.sh/docs/)  
- [OpenShift Documentation](https://docs.openshift.com/)
- [K8s & Openshift Concepts.md](https://github.com/netagolani/Onboarding-Newbies/blob/refactor/openshift/Chapter%204%20-%20Devops%20%26%20Devlopment/assets/K8s%20%26%20Openshift%20Concepts.md) - Must Knows

---

# Day 1 – Kubernetes & Helm Concepts

### ❓ Guide Questions

1. What is Kubernetes, and what problems does it solve compared to running containers manually on vm?  

A:

כלי שמנהל ומתזמן containerים. במקום שאני אדאג לכל הcontainerים ידנית, זה חוסך לי את העבודה ויודע לבצע scaling בעצמו. אם אני פתאום לא צריך containerים הוא ידע לשחרר אותם בשביל המשאבים. יש שם שכבות הגנה וload balancing בין מכונות שונות.


2. You deploy a deployment specifying replicas: 3 to your cluster, but a node crash reduces the running pods to 2. How does the Kubernetes Controller Manager detect and resolve this discrepancy between the manifest and the cluster? (include `declarative manifest`, `reconciliation` and `controller managers` in your answer)

A:


3. Describe the main Kubernetes components and architecture.  
   Include: cluster, nodes, control plane, kubelet, API server, etcd, controllers.

A:

הארכיטקטורה של Kubernetes בנויה משני דברים עיקריים, הcontrol plane והworker nodes. שניהם ביחד מגדירים את הcluster. הworker nodes עושים host לpodים שמכילים את התוכנות אפליקציה שרצות. הcontrol plane אחראי על הניהול של הworkerים והpodים. לדוגמה, תזמון והרמת podים נוספים כשאין מספיק. איך הוא עושה את זה? דרך כמה תתי רכיבים שונים שהוא בנוי מהם. יש את הAPI server שהוא הfront end. אפשר לתקשר איתו בעזרת REST API דרך הkubectl או דרך הUI ממש. יש לו high availabity וscalability בעזרת horizontal scaling. עכשיו מפה זה כבר מעלה אתגרים, אם יש לנו כמה שרתי API איך אנחנו יודעים לתזמן את הקריאות והכתיבות שלהם שתהיה אמת אחת? מאיפה הם ישיגו את המידע שלהם וישמרו אותו? צריך מקום עקבי לשמור בו את עדכוני הstate. הוא שומר את המידע על הcluster במקום שנקרא הetcd, שהוא key value store עקבי ומאוד זמין. איך זה מתבצע? הetcd cluster בוחר leader שכל הכתיבות הולכות אליו. הוא כותב את הכתיבות האלו בlog שלו, נותן אותם לשאר הnodes שידעו לשמור את זה אצלם ועושה commit לכתיבה רק אחרי שלפחות רוב עשו את זה. אם הוא קורס, שאר הnodes עושים בחירות על מי נהיה מנהיג. ככה אנחנו שורדים עד חצי קריסות. כן יש פה תקורה של הכתיבה עד שכל התהליך הרשתי מסתיים, אבל זו ההקרבה שלנו בשביל השרידות. כל פעם שיש כתיבה חדשה אין דריסה, אלא נוצרת גרסה חדשה. ככה אנחנו בעצם מסוגלים לעשות rollbacks. זה נקרא resourceversion, לכל אובייקט יש revision number. לכן יש לנו compactions כדי שהetcd לא ימשיך לגדול במימדים עצומים מדי. יש גם דהפרגמנטציה כדי אשכרה לפנות את המקום. יש גם quota שאם הוא מגיע אליה הוא לא יקבל כתיבות נוספות ואז כל הcontrol plane לא מקבל שינויים. הגודל הדיפולטי הוא 2GB, אפשר לשנות עם -quota-backend-byte. אם עוברים את 8GB הוא נותן לך אזהרה שזה כנראה מוגזם. בגלל חסרונות של הetcd יש את kine שאפשר להחליף את הetcd בDB עם API לפני כן והAPI server בכלל לא מודע לשינוי. הרכיב הבא הוא הkube scheduler. הוא מאזין לpodים שנוצרים שאין להם nodeים משוייכים אליהם, ובוחר node שהם ירוצו עליו. כמובן יש המון החלטות שם, לפי הגדרות משאבים, מגבלות תוכנה וחומרה וכו'. 

4. What is Helm, and why is it used?  
   Explain charts, values.yaml, templating, and how Helm simplifies deployments.

5. What is GitOps? Compare GitOps to DevOps. What is ArgoCD? Describe the basics operations in ArgoCD. Describe what is Iac and why do we need to use it? 

---

# Day 2 – Hands-On Labs (Kubernetes & Helm)

### ⚠️ Important

There are **two versions of this exercise**:

- Internal lab (provided by the team)  
- External lab (public platforms)  

👉 **You must ask your mentor which version you are required to complete before starting.**

---

## 🧪 Lab Tasks (External Option)

### Kubernetes Core Practice

👉 Start here:  
- [KillerCoda Kubernetes Labs](https://killercoda.com/kubernetes)

**You must complete the following scenarios:**

- Kubernetes Basics  
- Kubernetes Pods  
- Kubernetes Deployments  

---

### 🎯 Required Skills (Must Demonstrate)

During the labs, you must perform:

- Deploy an application (nginx or similar)  
- Expose it using a Service  
- **Scale the deployment (replicas up/down)**  
- **Perform a Rolling Update (change image/version)**  
- Inspect logs and running pods  

---

### Helm Hands-On Lab

👉 Helm practice:  
- [KillerCoda Helm Labs](https://killercoda.com/helm)

Tasks:

- Install a Helm chart  
- Modify values.yaml  
- Perform upgrade  
- Uninstall release  

---

## 🔄 Alternatives

Assignment: Compare two Kubernetes deployment approaches:

- Helm Charts vs Raw Kubernetes YAML manifests

Deliverable:
- 1–2 sentences comparison  
- Include a real-world use case for each  

Goal:
Understand the trade-offs between templated/package-based deployments and manual resource definitions.

---

## 🎯 User Story & Scenario

Assignment: Describe a real-world Kubernetes deployment using Helm.

Deliverable (2 paragraphs):

- Describe a service (e.g., API) deployed to Kubernetes  
- Explain how deployment is managed using Helm (chart, values.yaml, releases)  
- Describe how Helm helps manage environments (dev/staging/prod) and simplifies updates (e.g., rolling upgrades)  

---

## 🎯 Deliverable

By the end of this module, you should have:

- Completed the assigned labs (internal or external, per mentor decision)  
- Successfully deployed and exposed an application in Kubernetes  
- Demonstrated scaling and rolling updates  
- Used Helm to install and manage an application  
- Demonstrated ability to inspect and debug workloads 
