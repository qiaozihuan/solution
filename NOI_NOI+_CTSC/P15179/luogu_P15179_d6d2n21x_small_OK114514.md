# P15179 [SWERC 2021] Pandemic Restrictions 题解
[原题戳这](https://www.luogu.com.cn/problem/P15179 "P15179")  
前置芝士：[费马点](https://baike.baidu.com/item/%E8%B4%B9%E9%A9%AC%E9%97%AE%E9%A2%98/18897961 "费马点")、[余弦定理](https://baike.baidu.com/item/%E4%BD%99%E5%BC%A6%E5%AE%9A%E7%90%86/957460 "余弦定理")、[三分](https://oi-wiki.org/basic/binary/#%E4%B8%89%E5%88%86%E6%B3%95 "三分")、[三角函数](https://baike.baidu.com/item/%E4%B8%89%E8%A7%92%E5%87%BD%E6%95%B0/1652457 "三角函数")、[凸函数](https://baike.baidu.com/item/%E5%87%B8%E5%87%BD%E6%95%B0/3371735?fromModule=lemma_inlink "凸函数")。  
~~几何真难。~~
## 题意
对于笛卡尔坐标系上的三个点 $A,B,C$，选定一点 $P$ 使得此点与前面三点中任意两点的“相聚距离”最大值尽量小。  
注：此处某三个点的“相聚距离”指，在坐标系上选出一个点 $Q$ 使得此三点各自与 $Q$ 的欧几里得距离之和最小。  

因此，题意可以化为，求：
$$
\min_{P \in \mathbb{R}^{2}} \max (f(P,A,B),f(P,A,C),f(P,B,C))
$$
其中：
$$
f(A,B,C)=\min_{Q \in \mathbb{R}^{2}} (d_{A,Q}+d_{B,Q}+d_{C,Q})
$$
其中 $d$ 表示两点的欧几里得距离。

## 思路
先考虑 $f$ 函数怎么计算，下文称此为**费马距离**。
### 费马距离
将 $f$ 函数中三点连为三角形，不难发现最优的 $Q$ 就是三角形中的费马点。  
分类讨论。  

1.最大内角 $\ge 120^{\circ}$  
由定理得，此时费马点一定是钝角顶点，费马距离等于该顶点到另外两个顶点的距离之和。  
如何判断条件成立？由余弦定理，我们知道：  
$$
a^2=b^2+c^2-2bc \cos A
$$
其中 $A$ 为一角，$a$ 为其对边。  
令 $A$ 为最大内角，转移并代入得：
$$
\cos A=\frac{d_{A,B}^2+d_{A,C}^2-d_{B,C}^2}{2d_{A,B}d_{A,C}}
$$
由于 $\cos 120^{\circ}=-\frac{1}{2}$ 且在 $120^{\circ} \sim 180^{\circ}$ 中 $\cos$ 函数单调递减，所以若 $\cos A \le -\frac{1}{2}$，则 $A \ge 120^{\circ}$。  
此时：  
$$
f(A,B,C)=d_{A,B}+d_{A,C}
$$

2.最大内角 $< 120^{\circ}$  
此时费马点在三角形内部，且满足：
$$
\angle{APB}=\angle{APC}=\angle{BPC}=120^{\circ}
$$
由公式得：
$$
f(A,B,C)=\sqrt {\frac{d_{A,B}^2+d_{A,C}^2+d_{B,C}^2+4\sqrt{3} \Delta}{2}}
$$
其中 $\Delta$ 是三角形面积，这里我们用叉积计算：
```
cross=fabs((b.x-a.x)*(c.y-a.y)-(b.y-a.y)*(c.x-a.x)))/2.0;
```
## 三分
### 凸函数的证明
显然的，对于点 $A,B$，函数 $g(Q)=d_{A,Q}+d_{B,Q}$ 是关于 $Q$ 的凸函数。  
则，我们可以将 $f(A,B,P)$ 转为：
$$
f(A,B,P)=\min_{Q \in \mathbb{R}^{2}} (g(Q)+d_{P,Q})
$$
取两点 $P_1,P_2$，设它们的最优决策点为 $Q_1,Q_2$，则：
$$
f(A,B,P_1)=g(Q_1)+d_{P_1,Q_1}
$$
$$
f(A,B,P_2)=g(Q_2)+d_{P_2,Q_2}
$$
令
$$
P_K=KP_1+(1-K)P_2
$$
$$
Q_K=KQ_1+(1-K)Q_2
$$
利用范数的三角不等式和 $g(Q)$ 的凸性：
$$
\begin{aligned}
  f(A,B,P_K) &\le d_{P_K,Q_K}+g(Q_K) \\
             &\le K(g(Q_1)+d_{P_1,Q_1})+(1-K)(g(Q_2)+d_{P_2,Q_2}) \\
             &= Kf(A,B,P_1)+(1-K)f(A,B,P_2)
\end{aligned}
$$
所以 $f(A,B,P)$ 在 $A,B$ 固定的情况下是凸函数。  
显然的，$r(P)=\max(f(A,B,P),f(A,C,P),f(B,C,P))$ 在三点固定的情况下也是一个二维凸函数。

### 三分搜索
由于 $r(x,y)$ 在固定 $x$ 的情况下是关于 $y$ 的一元凸函数，所以我们可以使用三分搜索。  
我们又定义 $h(x)=\min_{y} r(x,y)$。由于 $r(x,y)$ 是联合凸函数，对部分变量取最小值后，$h(x)$ 仍然是凸函数。  
所以我们外层三分 $x$，内层三分 $y$ 以得出答案。  
范围取每个人 $x$ 与 $y$ 的 $\min$ 和 $\max$，若宽度为 $0$ 手动扩一下，防止三分区间退化。  

### 精度
函数为凸函数，求导麻烦，所以用三分。  
迭代 $I$ 次后，区间长度缩为原来的 $(\frac{2}{3})^{I}$。这里我们取 $I=100$，就可以满足要求的 $10^{-4}$。

### 复杂度
每次得到函数值需要三次计算费马距离，时间复杂度是常数。  
两层三分，时间复杂度为：  
$$
O(I^2)
$$
其中 $I=100$。实测最大点跑 10ms，飞快。  
[提交记录](https://www.luogu.com.cn/record/294497680 "submitted")。
## 代码
::::success[AC Code]
```
#include<bits/stdc++.h>
#define AC ios::sync_with_stdio(0);cin.tie(0),cout.tie(0)
#define AK return 0
#define rd(x) cin>>x
#define pt(x) cout<<x
#define rep(i,x,y) for(ll i=(x);(i)<=(y);++i)
#define down(i,x,y) for(ll i=(x);(i)>=(y);--i)
#define rp(i,p) for(auto i:p)
#define mx(x,y) x=max(x,y)
#define mn(x,y) x=min(x,y)
#define End(x) {pt(x);return ;}
#define repEnd(x) {pt(x);break;}
using namespace std;
typedef long long ll;
const int N=1e5+10;
const double dif=1e-12;
const int mod=1e9+7;
const int inf=1e9;
const ll linf=1e18;
double lx,ly,rx,ry;
struct Point{
    double x,y;
}A,B,C;
bool check(double x,double y,double z){
    double cos_val=(x*x+y*y-z*z)/(2.0*x*y);
    if(cos_val<-1.0) cos_val=-1.0;
    if(cos_val>1.0) cos_val=1.0;
    return cos_val<=-0.5;
}
double dist(const Point& a,const Point& b){
    return hypot(a.x-b.x,a.y-b.y);
}
double ferSum(Point a,Point b,Point c){
    double ab=dist(a,b),ac=dist(a,c),bc=dist(b,c);
    if(ab<dif||ac<dif||bc<dif) return max({ab,ac,bc});
    if(check(ab,ac,bc)) return ab+ac;
    if(check(ab,bc,ac)) return ab+bc;
    if(check(ac,bc,ab)) return ac+bc;
    return sqrt((ab*ab+ac*ac+bc*bc+2.0*sqrt(3.0)*fabs((b.x-a.x)*(c.y-a.y)-(b.y-a.y)*(c.x-a.x)))/2.0);
}
double getres(const Point& P){
    return max({ferSum(P,A,B),ferSum(P,A,C),ferSum(P,B,C)});
}
double search(double x,double ly,double ry){
    rep(i,0,99){
        double m1=ly+(ry-ly)/3.0,m2=ry-(ry-ly)/3.0;
        double f1=getres({x,m1}),f2=getres({x,m2});
        if(f1<f2) ry=m2;
        else ly=m1;
    }
    return getres({x,(ly+ry)/2.0});
}
void File(const char *str){
    string In=string(str)+".in",Out=string(str)+".out";
    freopen(In.c_str(),"r",stdin);
    freopen(Out.c_str(),"w",stdout);
}
void work(){
    rd(A.x),rd(A.y),rd(B.x),rd(B.y),rd(C.x),rd(C.y);
    lx=min({A.x,B.x,C.x}),rx=max({A.x,B.x,C.x}),ly=min({A.y,B.y,C.y}),ry=max({A.y,B.y,C.y});
    if(rx-lx<1e-9) lx-=1e-5,rx+=1e-5;
    if(ry-ly<1e-9) ly-=1e-5,ry+=1e-5;
    rep(i,0,99){
        double maxn1=lx+(rx-lx)/3.0,maxn2=rx-(rx-lx)/3.0;
        if(search(maxn1,ly,ry)<search(maxn2,ly,ry)) rx=maxn2;
        else lx=maxn1;
    }
    printf("%.10lf",search((lx+rx)/2.0,ly,ry));
}
int main(){
	int T;
	T=1;
	while(T--) work();
	AK;
}
```
::::
## 后记
第一篇紫题题解。  
马上就要 AFO 了，在退役之前再多写一点题解吧。
