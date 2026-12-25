upt on 2024/12/10：感谢评论区老哥给的 hack，把所有颜色都只有一个位置的情况改好了。
### 题意
求一个形如 $\sum_{S}\min_{i\in S}(x-k_i)^2 $ 的函数的最小值点。
### 分析
容易发现从数轴上扫过去时，对于一种颜色考虑 $(x-k_i)^2$ 取到 $\min$ 时的 $k_i$ 的变化次数是 $O(|S|)$ 的，变化的点就是 $k_i$ sorted 以后相邻两值的平均数，证明显然。

所以把这些变化的点全部拿出来总量是 $O(n)$ 的，于是就可以排序扫一遍的同时把原式里的 $\min$ 给拿掉，变成一车抛物线的求和，显然也是一个抛物线，所以直接动态维护总和得到的抛物线三项各自的系数，修改一条也是容易的。然后变成二次函数区间内最值点，初中数学课内内容，不多赘述。

时间复杂度 $O(n\log n)$，瓶颈是排序。
### 代码

```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define inf 4e18
#define eb emplace_back
#define pii pair<int,int>
#define pdi pair<double,int>
#define mkpr make_pair
#define fir first
#define sec second
#define double long double
inline int read(){
	char ch=getchar();int x=0,w=1;
	while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+ch-48,ch=getchar();return w==1?x:-x;
}
const int maxn=1e5+5;
int n,m;
double A,B,C;
double mn,ans;
vector<int> p[maxn];
vector<pdi> t;
int ch[maxn];
double mnpos(double a,double b,double c,double l,double r){
	double k=(-b)/a*0.5;
	if(k<l) return l;
	if(k>r) return r;
	return k;
}
double calc(double a,double b,double c,double x){return a*x*x+b*x+c;}
signed main(){
	#ifndef ONLINE_JUDGE
	freopen("data.in","r",stdin);
	freopen("test.out","w",stdout);
	#endif
	cin.tie(0),cout.tie(0);
	n=read(),m=read();
	for(int i=1;i<=m;i++){
		int x=read(),k=read();
		p[k].eb(x);
	}
	for(int i=1;i<=n;i++){
		if(p[i].empty()) continue;
		ch[i]=0,A+=1,B-=p[i][0]*2,C+=p[i][0]*p[i][0];
		for(int j=1;j<p[i].size();j++) t.eb((p[i][j-1]+p[i][j])*0.5,i);
	}
	sort(t.begin(),t.end());mn=inf;
	double x=mnpos(A,B,C,-inf,(t.size()?t[0].fir:inf));
	if(calc(A,B,C,x)<mn){
		mn=calc(A,B,C,x);
		ans=x;
	}
	for(int i=0;i<(int)t.size()-1;i++){
		int x=t[i].sec,k=(++ch[x]);
		A--,B+=p[x][k-1]*2,C-=p[x][k-1]*p[x][k-1];
		A++,B-=p[x][k]*2,C+=p[x][k]*p[x][k];
		double X=mnpos(A,B,C,t[i].fir,t[i+1].fir);
		if(calc(A,B,C,X)<mn){
			mn=calc(A,B,C,X);
			ans=X;
		}
	}
	if(t.size()){
		A=B=C=0;
		for(int i=1;i<=n;i++){
			if(p[i].empty()) continue;
			A+=1,B-=p[i][p[i].size()-1]*2,C+=p[i][p[i].size()-1]*p[i][p[i].size()-1];
		}
		x=mnpos(A,B,C,t[t.size()-1].fir,inf);
		if(calc(A,B,C,x)<mn){
			mn=calc(A,B,C,x);
			ans=x;
		}
	}
	printf("%.4Lf\n",ans);
	return 0;
}
```
