[题目传送门](https://www.luogu.com.cn/problem/solution/P5381)

## P5381 [THUPC2019] 不等式

~~（是我就把这题改成强制在线）~~

首先，我们有 $|ax+b|=|-ax-b|=|a||x+\dfrac{b}{a}|$。

考虑很经典的，$\sum_{i=1}^k|x+d_i|\;(d_i\le d_{i+1})$ 的几何意义是什么。很明显，在数轴上，$|x+d_i|$ 就是 $x$ 到 $-d_i$ 的距离。那么，$\sum_{i=1}^k|x+d_i|$ 就是我们在数轴上每个 $-d_i$ 的位置都放一个点，$x$ 到它们的距离和。

结论是，$\sum_{i=1}^k|x+d_i|$ 在 $x=-d_{\lceil \frac{k}{2} \rceil}$ 取到最小值。感性理解一下，$x$ 往左挪，它右边的点 $(-d_i)$ 的 $|x+d_i|$ 就会增大，左边的 $|x+d_i|$ 就会减小。所以 $x$ 肯定是往点多的方向移动更好，就移动到中位数就行了。

$\sum_{i=1}^k|a_ix+b_i|=\sum_{i=1}^k|a_i||x+\dfrac{b_i}{a_i}|$ 就相当于在每一个 $-\dfrac{b_i}{a_i}$ 放 $|a_i|$ 个点而不是一个点，同样找到一个左右两侧点的个数相同的 $x$ 就可以求最小值了。

所以我们需要一个数据结构维护一个 $(a_i,b_i)$ 的序列并且支持：

- 保持按 $-\dfrac{b_i}{a_i}$ 排序；

- 插入；

- 查询带权 $(a_i)$ 中位数；

- 给定 $x$，可以求 $\sum_{i=1}^k|a_ix+b_i|$。

对于求值操作，对于 $-\dfrac{b_i}{a_i}$ 在 $x$ 的两侧的 $(a_i,b_i)$，分别维护 $\sum a$ 和 $\sum b$ 即可。

写个平衡树就可以解决，我这里用的是 FHQ-Treap，跑得很慢，但是还有比我更慢的。

注意 $a=0$ 的特判， `long long` 和 `double`。

时间复杂度 $O(nlogn)$，空间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
typedef long long ll;
int tr[500005][2],pri[500005];
ll sa[500005],sb[500005];
int a[500005],b[500005];
double z[500005];
int tot=0;
int rt=0;
//fhq treap
int newnode(int ta,int tb){
	++tot;
	a[tot]=sa[tot]=ta;
	b[tot]=sb[tot]=tb;
	pri[tot]=rand();
	tr[tot][0]=tr[tot][1]=0;
	z[tot]=(double)tb/-ta;
	return tot;
}
void pushup(int x){
	sa[x]=sa[tr[x][0]]+sa[tr[x][1]]+a[x];
	sb[x]=sb[tr[x][0]]+sb[tr[x][1]]+b[x];
}
void split(int x,double v,int &tx,int &ty){
	if(x==0){
		tx=ty=0;
		return;
	}
	if(z[x]<=v){
		tx=x;
		split(tr[x][1],v,tr[x][1],ty);
	}
	else{
		ty=x;
		split(tr[x][0],v,tx,tr[x][0]);
	}
	pushup(x);
}
int merge(int x,int y){
	if(x==0 || y==0)return x+y;
	if(pri[x]<pri[y]){
		tr[x][1]=merge(tr[x][1],y);
		pushup(x);
		return x;
	}
	else{
		tr[y][0]=merge(x,tr[y][0]);
		pushup(y);
		return y;
	}
}
double query(int x,ll ca){
	if(ca<=sa[tr[x][0]])return query(tr[x][0],ca);
	if(ca<=sa[tr[x][0]]+a[x])return z[x];
	return query(tr[x][1],ca-sa[tr[x][0]]-a[x]);
}
int ina[500005],inb[500005];
void output(int x){
	//调试
	if(!x)return;
	output(tr[x][0]);
	printf("%d %d %.4lf\n",a[x],b[x],z[x]);
	output(tr[x][1]);
}
int main(){
	srand(0114507537);//生日
	scanf("%d",&n);
	ll reb=0;
	for(int i=1;i<=n;i++)scanf("%d",&ina[i]);
	for(int i=1;i<=n;i++)scanf("%d",&inb[i]);
	for(int i=1;i<=n;i++){
		double tz;
		int ta=ina[i],tb=inb[i];
		if(ta<0)ta=-ta,tb=-tb;
		int tx,ty;
		if(ta==0)reb+=abs(tb);//注意有abs()
		else{
			double tz=(double)tb/-ta;
			split(rt,tz,tx,ty);
			rt=merge(merge(tx,newnode(ta,tb)),ty);
		}
		tz=query(rt,(sa[rt]+1)/2);//x
		split(rt,tz,tx,ty);
		printf("%.10lf\n",reb+tz*sa[tx]+sb[tx]-sb[ty]-tz*sa[ty]);//零点在 tz 两侧的分别计算
		rt=merge(tx,ty);
	}
	return 0;
}
```
