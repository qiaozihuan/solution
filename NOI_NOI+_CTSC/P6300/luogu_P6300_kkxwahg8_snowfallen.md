尝试统计拼起来的木棍长度为 $x$ 的配对数量。

设 $g_l$ 为长度为 $l$ 的木棍的数量。

发现两根木棍长度 $i$ 和 $j$ 满足 $i+j=x$ 的时候可以对 $x$ 的答案产生 $\min(g_i,g_j)$ 的贡献，这是显而易见的。

这个形式很像卷积，但是里面的贡献是 $\min$，我们怎么办呢？

尝试把 $\min$ 拆成乘法，有式子 $\min(x,y)=\sum_{k=1}^V [k\le x][k\le y]$。

所以设长度为 $x$ 的答案为 $f_x$，有式子 $f_x=\sum_{k=1}^n \sum_{i+j=x}[k\le g_i][k\le g_j]$。

但这样直接做卷积是 $O(nm\log m)$ 的，我们得继续优化。

发现 $g_i$ 较大的位置很少，尝试以此优化。

于是我们注意到一个显然的事情 $\sum_{i=1}^m g_i=n$，所以 $g_i\ge B$ 的位置最多有 $\dfrac{n}{B}$ 个，那么遇到这种东西常见的操作就是根号分治然后平衡复杂度了。

设阈值为 $B$，对于小于等于 $B$ 的部分可以卷积 $O(Bm\log m)$ 做。

对于大于等于 $B$ 的部分，我们不枚举 $k$ 了，直接暴力枚举可能的 $i$ 和 $j$ 算剩下的贡献，时间复杂度 $O(\dfrac{n^2}{B^2})$。

接着平衡复杂度 $Bm\log m=\dfrac{n^2}{B^2}$，得出 $B=\sqrt[3]{\dfrac{n^2}{m\log m}}$ 最优。

时间复杂度为 $O(\sqrt[3]{n^2m^2\log^2 m})$。

于是这题就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const double PI=acosl(-1);
int n,m;
struct node{//xi+y
	double x,y;
	node(double a){
		x=0,y=a;
	}
	node(double a,double b){
		x=a,y=b;
	}
};
inline node operator + (node x,node y){
	return node(x.x+y.x,x.y+y.y);
}
inline node operator - (node x,node y){
	return node(x.x-y.x,x.y-y.y);
}
inline node operator * (node x,node y){
	return node(x.x*y.y+x.y*y.x,x.y*y.y-x.x*y.x);
}
int R[4000010];
void FFT(vector<node>&a,int val){
    int L=log2(a.size())-1;
    for(int i=0;i<a.size();i++) R[i]=(R[i>>1]>>1)|((i&1)<<L);
	int n=a.size()-1;
	for(int i=0;i<=n;i++) if(i<R[i]) swap(a[i],a[R[i]]);
	for(int mid=1;mid<=n;mid*=2){
		node Wn=node(val*sin(2*PI/(mid*2)),cos(2*PI/(mid*2))),w=1;;
		for(int j=0;j<=n;j+=mid*2){
			node w=1;
			for(int k=0;k<mid;k++,w=w*Wn){
				node x=a[j+k],y=w*a[j+k+mid];
				a[j+k]=x+y,a[j+k+mid]=x-y;
			}
		}
	}
}
inline vector<int> MUL(vector<node>a,vector<node>b){
	int n=a.size()-1,m=b.size()-1;
	int len=1;while(len<=n+m) len*=2;
	len--;
	for(int i=len;i>n;i--) a.push_back(0);
	for(int i=len;i>m;i--) b.push_back(0);
	FFT(a,1),FFT(b,1);
	for(int i=0;i<=len;i++) a[i]=a[i]*b[i];
	FFT(a,-1);
	vector<int>c;
	for(int i=0;i<=n+m;i++) c.push_back((int)(a[i].y/(len+1)+0.5));
	return c;
}
int g[100010],f[200010],B;
vector<node>a;
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	cin>>n>>m,B=cbrt((double)(n*n)/(m*log2(m)));
	for(int i=1;i<=n;i++){int x;cin>>x;g[x]++;}
	for(int i=1;i<=B;i++){
		a.clear();
		for(int j=0;j<=m;j++) a.push_back(i<=g[j]);
		vector<int>c=MUL(a,a);
		for(int j=1;j<=2*m;j++) f[j]+=c[j];
	} 
	vector<int>pos;
	for(int i=1;i<=m;i++) if(B<g[i]) pos.push_back(i);
	for(int j=0;j<pos.size();j++) for(int k=0;k<pos.size();k++) f[pos[j]+pos[k]]+=min(g[pos[j]],g[pos[k]])-B;
	int mx=0;
	for(int i=1;i<=2*m;i++) mx=max(mx,f[i]);
	for(int i=1;i<=2*m;i++) if(f[i]==mx){
		cout<<(mx>>1)<<" "<<i;
		return 0;
	}
	return 0;
}
```
