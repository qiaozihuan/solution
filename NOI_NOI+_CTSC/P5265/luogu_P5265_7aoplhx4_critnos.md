~~你是？~~

萌新刚学牛顿迭代，写个板子 O_o

求 $G(x)$ 满足 $\sin G(x)=A(x)$。

设 $F(G(x))=\sin G(x)-A(x)$，然后牛顿迭代：

$$G(x)=G_0(x)-\dfrac {F(G_0(x))} {F'(G_0(x))}$$

$$G(x)=G_0(x)-\dfrac {\sin G_0(x)-A(x)} {\cos G_0(x)}$$

即可。

$\tan$ 同理可得

$$G(x)=G_0(x)-\cos G_0(x)(\sin G_0(x)-\cos G_0(x)A(x))$$

套隔壁三角函数的板子，需要一点常数优化。
