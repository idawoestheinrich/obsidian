# Übung 6 – Ausführliche Musterlösung

## Aufgabe 11: Brewsterprisma

### Grundlagen

Ein Prisma besteht aus einem optisch transparenten Material mit dem Brechungsindex (n). Trifft Licht auf das Prisma, wird es beim Eintritt und beim Austritt gebrochen.
Dabei gelten die folgenden Bezeichnungen:
- (\theta_{e1}): Einfallswinkel an der ersten Grenzfläche

- (\theta_{t1}): Brechungswinkel innerhalb des Prismas an der ersten Grenzfläche
    
- (\theta_{e2}): Einfallswinkel innerhalb des Prismas an der zweiten Grenzfläche
    
- (\theta_{t2}): Austrittswinkel an der zweiten Grenzfläche
    
- (\alpha): Apexwinkel des Prismas
    
- (\delta): Gesamter Ablenkungswinkel
    
- (n): Brechungsindex des Prismas
    

Für die Berechnungen benötigen wir insbesondere das Snelliussche Brechungsgesetz:

[  
n_1\sin(\theta_1)=n_2\sin(\theta_2)  
]

Da das Licht zunächst aus Luft (näherungsweise (n_1=1)) in das Prisma eintritt, gilt:

[  
\sin(\theta_{e1})=n\sin(\theta_{t1})  
]

Beim Austritt aus dem Prisma in die Luft gilt:

[  
n\sin(\theta_{e2})=\sin(\theta_{t2})  
]

---

### Aufgabe 11a: Herleitung der allgemeinen Gleichung für den Ablenkungswinkel

**Gesucht:** Die allgemeine Gleichung (3.8) aus dem Buch von Zinth.

Die gesuchte Gleichung lautet:

[  
\boxed{  
\delta=\theta_{e1}-\alpha+  
\arcsin\left(  
\sin\alpha\sqrt{n^2-\sin^2\theta_{e1}}  
-\sin\theta_{e1}\cos\alpha  
\right)  
}  
]

Wir leiten diese Gleichung Schritt für Schritt her.

**Schritt 1: Geometrische Betrachtung des Ablenkungswinkels**

Aus der Skizze des Prismas ergibt sich zunächst:

[  
\delta=\theta_{e1}-\theta_{t1}-\theta_{e2}+\theta_{t2}  
]

Außerdem gilt aufgrund der Winkelsumme im Prisma:

[  
\alpha=\theta_{t1}+\theta_{e2}  
]

Wir können also die beiden mittleren Winkel zusammenfassen:

[  
\theta_{t1}+\theta_{e2}=\alpha  
]

Einsetzen in die erste Gleichung:

[  
\delta=\theta_{e1}-(\theta_{t1}+\theta_{e2})+\theta_{t2}  
]

Damit erhalten wir:

[  
\boxed{\delta=\theta_{e1}-\alpha+\theta_{t2}}  
]

Die ersten beiden Terme der gesuchten Gleichung sind damit bereits hergeleitet.

Es fehlt nur noch die Berechnung von (\theta_{t2}).

**Schritt 2: Snelliussches Gesetz an der ersten Grenzfläche**

Beim Eintritt in das Prisma gilt:

[  
\sin(\theta_{e1})=n\sin(\theta_{t1})  
]

Wir lösen nach (\theta_{t1}) auf:

[  
\sin(\theta_{t1})=\frac{\sin(\theta_{e1})}{n}  
]

Nun wenden wir den Arkussinus an:

[  
\boxed{  
\theta_{t1}=  
\arcsin\left(\frac{\sin(\theta_{e1})}{n}\right)  
}  
]

**Schritt 3: Berechnung des zweiten inneren Winkels**

Aus der geometrischen Beziehung

[  
\alpha=\theta_{t1}+\theta_{e2}  
]

folgt durch Umstellen:

[  
\theta_{e2}=\alpha-\theta_{t1}  
]

Wir setzen den Ausdruck für (\theta_{t1}) ein:

[  
\theta_{e2}=  
\alpha-  
\arcsin\left(\frac{\sin(\theta_{e1})}{n}\right)  
]

**Schritt 4: Snelliussches Gesetz an der zweiten Grenzfläche**

Beim Austritt aus dem Prisma gilt:

[  
n\sin(\theta_{e2})=\sin(\theta_{t2})  
]

Wir lösen nach dem Austrittswinkel auf:

[  
\theta_{t2}=\arcsin(n\sin(\theta_{e2}))  
]

Nun setzen wir die Gleichung aus Schritt 3 ein:

[  
\theta_{t2}=  
\arcsin\left[  
n\sin\left(  
\alpha-  
\arcsin\left(\frac{\sin(\theta_{e1})}{n}\right)  
\right)  
\right]  
]

**Schritt 5: Einsetzen in die Ablenkungsgleichung**

Wir hatten bereits:

[  
\delta=\theta_{e1}-\alpha+\theta_{t2}  
]

Damit folgt:

[  
\delta=  
\theta_{e1}-\alpha+  
\arcsin\left[  
n\sin\left(  
\alpha-  
\arcsin\left(\frac{\sin(\theta_{e1})}{n}\right)  
\right)  
\right]  
]

Das ist bereits eine richtige Darstellung der Ablenkung.

Allerdings soll die Gleichung noch vereinfacht werden.

**Schritt 6: Trigonometrische Umformung**

Wir verwenden die Additionstheoreme:

[  
\sin(a-b)=\sin(a)\cos(b)-\cos(a)\sin(b)  
]

Wir setzen:

[  
a=\alpha  
]

[  
b=\arcsin\left(\frac{\sin(\theta_{e1})}{n}\right)  
]

Damit gilt:

[  
\begin{aligned}  
&\sin\left(  
\alpha-\arcsin\left(\frac{\sin\theta_{e1}}{n}\right)  
\right)\  
&=  
\sin\alpha\cdot  
\cos\left(\arcsin\left(\frac{\sin\theta_{e1}}{n}\right)\right)\  
&\quad-  
\cos\alpha\cdot  
\sin\left(\arcsin\left(\frac{\sin\theta_{e1}}{n}\right)\right)  
\end{aligned}  
]

Für den zweiten Sinusausdruck gilt unmittelbar:

\frac{\sin\theta_{e1}}{n}  
]

Für den