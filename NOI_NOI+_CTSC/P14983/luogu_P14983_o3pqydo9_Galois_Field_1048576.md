这篇题解主要介绍一下我是怎么切入发现可以用叉积刻画这件事的。设 $A,B$ 是两个人，它们出石头剪刀布的概率分别为 $x_A,y_A,z_A;x_B,y_B,z_B$。

如果我们写出期望值：
$$
E = (x_Az_B+y_Ax_B+z_Ay_B)-(x_Bz_A+y_Bx_A+z_By_A),
$$
可以发现它是一个行列式的形式：
$$
E = -\begin{vmatrix} 1&1&1\\x_A&y_A&z_A\\x_B&y_B&z_B\end{vmatrix}.
$$
现在就涉及到了四个点，$O(0,0,0), P(1,1,1), A(x_A,y_A,z_A), B(x_B,y_B,z_B)$。但是很明显我们希望得到一个平面上的公式。现在这个平面是 $\alpha:x+y+z=1$，不是一个子空间。考虑平移：
$$
E = -\det(P,A,B) = -\det\left(P,A-\dfrac P3,B-\dfrac P3\right).
$$
那么根据“底面积乘高”的公式，其有向底面积就是 $\det\left(A-\dfrac P3, B-\dfrac P3\right)$，高是定值。用你自己喜欢的方式把 $\beta:x+y+z=0$ 映射到 $\mathbb R^2$ 就好。普遍上采用：$A'(y_A-x_A,z_A-x_A), B'(y_B-x_B,z_B-x_B)$。则 $E = A' \times B'$。
