这篇文章是我发的第一篇题解，这道题也是我 A 的第一道黑题。

遥想当年，适逢初二，蒟蒻一枚，试为此题，昼不能食，夜不能寐，调试三日方 A。一载春秋若白驹过隙矣，其间 Hack 良多，苦时间不足，实力欠缺，无力纠正。今幸得余闲，特来 Debug，视码风丑陋，Bug 繁多，题解一塌糊涂，乃重构之。此中 Tab 与 space 混用，诚非我意也，望恕之。

———————————重构记

## [战争](https://www.luogu.com.cn/problem/P4557)

抽象版题面：会冲突当且仅当 $\exist\boldsymbol v_1\in C_1,\boldsymbol v_2\in C_2$ 满足 $\boldsymbol v_2+\boldsymbol d=\boldsymbol v_1$。

移项得 $\boldsymbol d=\boldsymbol v_1-\boldsymbol v_2$，因此检索 $\boldsymbol v_1-\boldsymbol v_2$ 的所有可能性，看其包不包含向量 $\boldsymbol d$ 即可。

即，令 $C_3=\{\boldsymbol v_1-\boldsymbol v_2|\boldsymbol v_1\in C_1,\boldsymbol v_2\in C_2\}$，答案即为 $[\boldsymbol d\in C_3]$，这是一个闵可夫斯基和的形式。

## Definition

二维点集 $A,B$ 的闵可夫斯基和定义为 $C=\{\boldsymbol a+\boldsymbol b|\boldsymbol a\in A,\boldsymbol b\in B\}$。

有点像直积。

### Lemma 1

两个凸包的闵可夫斯基和仍是凸包。

让我们回顾一下凸包的定义：任意两个点的连线都在该多边形内的多边形，亦即：$C$ 是凸包当且仅当 $\forall \boldsymbol a,\boldsymbol b\in C,x\in[0,1],s.t.\boldsymbol ax+\boldsymbol b(1-x)\in C$。

考虑证明如下：对任意 $C$ 中两点 $\boldsymbol a_1+\boldsymbol b_1$ 和 $\boldsymbol a_2+\boldsymbol b_2$，其中 $\boldsymbol a_1,\boldsymbol a_2\in A,\boldsymbol b_1,\boldsymbol b_2\in B$ ，证明其连线 $(\boldsymbol a_1+\boldsymbol b_1)x+(\boldsymbol a_2+\boldsymbol b_2)(1-x)$ 在 $C$ 中。

则 $(\boldsymbol a_1+\boldsymbol b_1)x+(\boldsymbol a_2+\boldsymbol b_2)(1-x)=\boldsymbol a_1x+\boldsymbol a_2(1-x)+\boldsymbol b_1x+\boldsymbol b_2(1-x)$，由于 $\boldsymbol a_1x+\boldsymbol a_2(1-x)\in A,\boldsymbol b_1x+\boldsymbol b_2(1-x)\in B$，因此它们的和 $\in C$。得证。

### Theorem 1

两个凸包的闵可夫斯基和上的边恰由两个凸包上的边不重不漏地组成。

感性理解。可以把闵可夫斯基和理解为把 $B$ 的一个端点限制在 $A$ 里面扫来扫去得到的点集，因此其和的边界应为把 $B$ 的一个端点限制在 $A$ 的边上扫出来的。

如果 $B$ 是逆时针在A上运动的，那么在扫描的过程中，充当“笔尖”的顶点（即把当前所在的边从凸包的另一侧靠近而切出来的点，或许叫对踵点？）也是在 $B$ 上逆时针旋转变动的。当它在 $A$ 的边上运动时，扫出来的就是 $A$ 的边，当它驻留在 $A$ 的顶点上时，如果“笔尖”从 $b_i$ 变为 $b_{i+1}$ 那么 $b_i$ 到 $b_{i+1}$ 之间的 $B$ 的边就会被印下来。由于两个东西都是逆时针动的，而且 $A$ 上的边都会被扫到，$B$ 的“笔尖”从起点回到起点，因此两个凸包的闵可夫斯基和上的边恰由两个凸包上的边不重不漏地组成。

因此，我们可以对 $A,B$ 两个凸包上的边极角排序，以得到它们在 $C$ 上的出现顺序（显然，逆时针遍历凸包上的边时，其边的极角从 $[0,2\pi)$ 递增）。然后找到 $A$、$B$ 两凸包的起点 $\boldsymbol a_0$、$\boldsymbol b_0$（即纵坐标最小的点），易证 $\boldsymbol a_0+\boldsymbol b_0$ 也是 $C$ 的起点，然后在起点上依次放上边就可以了。

由于楼下的图挂了，我也来一张样例靓照。（

![](https://cdn.luogu.com.cn/upload/image_hosting/3hzn41tj.png)

## 查询凸包

在求出$ C_1$ 和 $C_2$ 的闵夫斯基和（闵可夫斯基差？）后，我们还要知道向量（直接视作点）$d$ 是否在凸包里。

为此，对于一个凸包![](https://cdn.luogu.com.cn/upload/image_hosting/f3mh4jzm.png)，把起点和其他点连线，得到一个三角剖分![](https://cdn.luogu.com.cn/upload/image_hosting/0jqdim07.png)。

然后二分找出点可能在哪个三角形里——如果把起点平移至原点，所连的线的极角是有序的，把一个小于平角的角，准确来说是第一条边旋转至最后一条边形成的角，划分成了 $n-2$ 块，然后二分找出它所属的块对应的凸包上的边，利用叉积就可以轻松判断是否在三角形里了。

## code

时间复杂度 $O(q\log n+n\log n)$。

```c++
#include<bits/stdc++.h>
using ll=long long;
const int N=1e6;
struct vector{
    int x,y;
    void input(){scanf("%d%d",&x,&y);}
}ch1[N],ch2[N],ch3[N],a[N];
vector operator+(vector a,vector b){return {a.x+b.x,a.y+b.y};}
vector operator-(vector a,vector b){return {a.x-b.x,a.y-b.y};}
vector operator-(vector a){return {-a.x,-a.y};}
ll operator*(vector a,vector b){return 1ll*a.x*b.y-1ll*a.y*b.x;}
ll operator&(vector a,vector b){return 1ll*a.x*b.x+1ll*a.y*b.y;}
ll square(vector a) {return a&a;}
vector origin;
bool cmp_vec(const vector& a,const vector& b){
    if(a.y>=0^b.y>=0) return a.y>=0;
    if(a.y==0&&b.y==0&&(a.x>0^b.x>0)) return a.x>0;
    if(a*b==0) return square(a)<square(b);
    return a*b>0;
}
bool cmp_pnt(const vector& a,const vector& b){
    return a.y<b.y||a.y==b.y&&a.x<b.x;
}
int stk[N],top;bool used[N];vector b[N];
void convex_hull(vector a[],int& n){
    std::sort(a+1,a+n+1,cmp_pnt);
    std::fill(used+1,used+n+1,0);
    stk[top=1]=1;
    for(int i=2;i<=n;i++){
        while(top>1&&(a[stk[top]]-a[stk[top-1]])*(a[i]-a[stk[top]])<=0) used[stk[top--]]=0;
        used[stk[++top]=i]=1;
    }
    int base=top;
    for(int i=n-1;i>=1;i--)if(!used[i]){
        while(top>base&&(a[stk[top]]-a[stk[top-1]])*(a[i]-a[stk[top]])<=0) used[stk[top--]]=0;
        used[stk[++top]=i]=1;
    }
    std::copy(a,a+n+1,b);
    for(int i=1;i<top;i++) a[i]=b[stk[i]];
    n=top-1;
}
bool in_hull(vector a,vector ch[],int n){
    if(a.y<0||a*ch[2]>0) return 0;
	int l=2,r=n;
	while(l<r){
		int mid=l+r+1>>1;
		if(ch[mid]*a>=0) l=mid;
		else r=mid-1;
	}
    if(l==n) return ch[n]*a==0&&square(a)<=square(ch[n]);
	return (ch[l+1]-ch[l])*(a-ch[l])>=0;
}
int main(){
	int n,m,q;scanf("%d%d%d",&n,&m,&q);
	for(int i=1;i<=n;i++) ch1[i].input();
	for(int i=1;i<=m;i++) ch2[i].input(),ch2[i]=-ch2[i];
	convex_hull(ch1,n),convex_hull(ch2,m);
	for(int i=1;i<=n;i++) a[i]=ch1[i%n+1]-ch1[i];
	for(int i=1;i<=m;i++) a[n+i]=ch2[i%m+1]-ch2[i];
	std::sort(a+1,a+n+m+1,cmp_vec);
    int p=1;ch3[1]={0,0};
	for(int i=1;i<=n+m;i++){
        if(i>1&&a[i]*a[i-1]==0) ch3[p]=ch3[p]+a[i];
        else ch3[p+1]=ch3[p]+a[i],++p;
    }
    --p;
	while(q--){
		vector d;d.input();d=d-(ch1[1]+ch2[1]);
		printf("%d\n",in_hull(d,ch3,p));
	}
}
```
