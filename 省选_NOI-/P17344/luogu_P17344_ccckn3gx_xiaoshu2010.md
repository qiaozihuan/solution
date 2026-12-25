（本题解中 $n=m_x+1$，$m=m_y+1$）

首先将题设条件转化为边与边之间的关系：
$$
A:l_1^2+l_2^2>l_3^2\\
B:l_1^2+l_2^2=l_3^2\\
C:l_1^2+l_2^2<l_3^2 \vee l_1+l_2 \neq l_3\\
D:l_1+l_2=l_3
$$
由于从网格中选取不同的三点的方案数是$\binom{nm}{3}$，因此只需统计其中三种关系，我选了后三种。

可以按照选取点横坐标和纵坐标的极差进行分类，再进行统计。设横坐标极差为 $x_1$，纵坐标极差为 $y_1$，则满足条件的答案等价于在左上角为 $(1,1)$，右上角为 $(x_1,y_1)$ 的网格中，选取三点且至少有一点在网格角点上的答案。

#### 1.三点均在角点上

此时三角形必定为直角三角形。

#### 2.有两个点在同一条边上的角点上，且另一点不在角点上

此时第三个点一定在对边上，可以 $\operatorname{O}(n)$ 的枚举第三个点的位置，判断是简单的。

#### 3.有两个点在相对的角点上，且另一点不在角点上

可以发现在两点连线上异于两点的网格点可与两点构成一组共线点，这样的点共有 $2(\gcd(x_1-1,y_1-1)-1$ 个。

其他情况下，三点只能构成钝角三角形。

#### 4.只有一点在角点上

先假设该点在右下角，其余情况与此相同。

设右下角点为 $A(x_1,y_1)$，左侧点为 $B(1,y_2)$，最上方点为 $C(x_3,1)$，可以枚举 $y_2$ 并统计答案。

过 $B$ 作 $AB$ 的垂线交网格上边于 $D$，则当 $C$ 在 $D$ 左侧时，构成钝角三角形。若 $D$ 在网格上，则可构成一个直角三角形。当 $C$ 在 $D$ 右侧时，$\angle ABC$ 为锐角。

若 $\angle ACB$ 为直角，则 $C$ 在以 $AB$ 为直径的圆上。当圆与上边无交点时，$\angle ACB$ 一定为锐角。否则，$C$ 在交点上时构成直角三角形，$C$ 在交点之间时构成钝角三角形。

由于过$A$ 垂直于 $AB$ 的直线与上边的交点一定在网格外，$\angle BAC$ 一定为锐角。

---

统计每个横坐标极差为 $x_1$，纵坐标极差为 $y_1$ 的方案后，将其乘以 $(n-y_1+1)(m-x_1+1)$ 加到答案上。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ld;
ll n,m,f[605][605],g[605][605],h[605][605],ans;
//f表示钝角三角形方案数，g表示直角三角形方案数，h表示直线方案数
ll ans1,ans2,ans3,ans4;
ll C(ll x){
	if(x<3)return 0;
	return x*(x-1)*(x-2)/6;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >>n>>m;
	++n;
	++m;
	for(int i=3;i<=n;i++){
		h[i][1]=i-2;
		ans4+=h[i][1]*(n-i+1)*m;
	}
	for(int i=3;i<=m;i++){
		h[1][i]=i-2;
		ans4+=h[1][i]*(m-i+1)*n;
	}
	for(int i=2;i<=n;i++){
		for(int j=2;j<=m;j++){
			for(int k=2;k<i;k++){
				ll s1=(ll)(j-1)*(j-1)+(ll)(i-k)*(i-k);
				ll s2=(ll)(i-1)*(i-1);
				ll s3=(ll)(k-1)*(k-1);
				ld x3=(ld)(i-k)*(k-1)/(j-1)+1;//x3为D点横坐标
				if(x3>=j){
					f[i][j]+=4*(j-2);
				}else{
					f[i][j]+=(floor(x3)-1)*4;
				}
				if(((i-k)*(k-1))%(j-1)==0&&x3<j){
					g[i][j]+=4;
					f[i][j]-=4;
				}
				ll b=2*(j+1),c=j*j+1-(s1-s2-s3);
				ld delta=b*b-8*c;
				if(delta<0)continue;
				ld x4=(b-sqrt(delta))/4,x5=(b+sqrt(delta))/4;//x4,x5为以AB为直径的圆与上边的交点
				ll x6=ceil(x4),x7=floor(x5);
				if(x6>=j)continue;
				if(x6<=1)x6=2;
				if(x7>=j)x7=j-1;
				f[i][j]+=4*(x7-x6+1);
				if(x4==floor(x4)&&x4>1&&x4<j){
					g[i][j]+=4;
					f[i][j]-=4;
				}
				if(x5==floor(x5)&&x5>1&&x5<j&&delta!=0){
					g[i][j]+=4;
					f[i][j]-=4;
				}
			}
			for(int k=2;k<j;k++){
				ll s1=(ll)(j-1)*(j-1);
				ll s2=(ll)(j-k)*(j-k)+(ll)(i-1)*(i-1);
				ll s3=(ll)(1-k)*(1-k)+(ll)(i-1)*(i-1);
				ll s[3]={s1,s2,s3};
				sort(s,s+3);
				if(s[0]+s[1]==s[2])g[i][j]+=2;
				if(s[0]+s[1]<s[2])f[i][j]+=2;
			}
			for(int k=2;k<i;k++){
				ll s1=(ll)(i-1)*(i-1);
				ll s2=(ll)(i-k)*(i-k)+(ll)(j-1)*(j-1);
				ll s3=(ll)(1-k)*(1-k)+(ll)(j-1)*(j-1);
				ll s[3]={s1,s2,s3};
				sort(s,s+3);
				if(s[0]+s[1]==s[2])g[i][j]+=2;
				if(s[0]+s[1]<s[2])f[i][j]+=2;
			}
			g[i][j]+=4;
			ll x6=__gcd(i-1,j-1);
			h[i][j]+=2*x6-2;
			f[i][j]+=2*(i*j-x6-1-2);
			ans3+=f[i][j]*(n-i+1)*(m-j+1);
			ans2+=g[i][j]*(n-i+1)*(m-j+1);
			ans4+=h[i][j]*(n-i+1)*(m-j+1);
		}
	}
	ans1=C(n*m)-ans2-ans3-ans4;
	cout <<ans1<<"\n"<<ans2<<"\n"<<ans3<<"\n"<<ans4;
	return 0;
}
```
