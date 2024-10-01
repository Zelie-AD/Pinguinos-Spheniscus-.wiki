Welcome to the Pinguinos-Spheniscus- wiki!
Aqui se pueden encontrar los códigos de los graficos hechos en R:

# **PCA (Principal Component Analysis)**
## Carga de las librerías y dependencia para la visualización
library(ggplot2)
library(stringr)

## Eigenvalues
### Carga de los datos de eigenvalues: 
Vec <- read.table("C:\\UC\\2024_2\\Genómica de la Conservación\\Penguin2-LD-0.1.eigenvec")
Val <- read.table("C:\\UC\\2024_2\\Genómica de la Conservación\\Penguin2-LD-0.1.eigenval")
Val$PC <- c(1:10)  #en el código anterior eran 20 filas, ahora son 10
colnames(Val) <- c("percent","PC")
print(Val)

### Graficamos  los eigenvalues en Barplot o Histogramas 
ggplot(Val[1:5,], aes(x=Val[1:5,]$PC, y=Val[1:5,]$percent), xlab = "PC") +
  geom_bar(stat = "identity", width = 0.5) +
  labs(y= "% variance", x = "PC")+
  lims(y=c(0,10)) +
  scale_y_continuous(breaks = c(0,2,4,6,8,10))

## Eigenvectors
### Cargar los datos de eigenvectors y cambiar ubicación
Vec <- read.table("C:\\UC\\2024_2\\Genómica de la Conservación\\Penguin2-LD-0.1.eigenvec")  
Vec <- Vec[,(1:5), drop=FALSE] 
colnames(Vec)<-c("ID","Species","PCA1","PCA2","PCA3") 
print(Vec$Species)  
print(Vec$ID) 

## Representación grafica 
### Graficamos los Componentes 1 y 2, es decir los ejes PC1 y PC2
p1 <- ggplot (Vec, aes(x= PCA1, y= PCA2, color = Species))+  
  geom_point(size=4)+  
  theme_classic()+  
  labs(x="PC1 (4.44%)", y="PC2 (2.84%)") +  
  theme(axis.title.x = element_text(face="bold", vjust=0, size=rel(1.5))) +  
  theme(axis.title.y = element_text(face="bold", vjust=1.5, size=rel(1.5)))+  
  theme(panel.border = element_rect(colour="black", fill=NA, size=1))  
print(p1)

p2 <- p1 + scale_colour_gradient(low = c("#CA3F3F","#64AD3F","#E8B547"))
print(p2)


### Graficamos los Componentes 2 y 3, es decir PC3 en función de PC2:
p3 <- ggplot (Vec, aes(x= PCA2, y= PCA3, color = Species))+
  geom_point(size=4)+
  theme_gray()+
  labs(x="PC2 (1.99%)", y="PC3 (1.8%)") +
  theme(axis.title.x = element_text(face="bold", vjust=0, size=rel(1.5))) +
  theme(axis.title.y = element_text(face="bold", vjust=1.5, size=rel(1.5))) +
  theme(panel.border = element_rect(colour="black", fill=NA, size=1))
print(p3)
p4 <- p3 + scale_colour_gradient(low = c("#CA3F3F","#64AD3F","#E8B547"))
print(p4)
