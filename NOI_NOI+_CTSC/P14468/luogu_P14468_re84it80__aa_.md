典典典
# 思路
考虑 DP。


我们设 $f_i$ 为转移了当前点后蓝色数量减去红色数量加 $3$ 后等于 $i$ 的最大值，$g_i$ 则为转移前。$a$ 为当前选红色的花费，$b$ 为当前选蓝色的花费。

$f_1=\max(-\infty,g_2+a)$

$f_2=\max(g_1+b,g_3+a)$

$f_3=\max(g_2+b,g_4+a)$

$f_4=\max(g_3+b,g_5+a)$

$f_5=\max(-\infty,g_4+b)$

容易写成 MAX-PLUS 矩阵乘法的形式。

$$
\begin{bmatrix} 
f_1&f_2&f_3&f_4&f_5
\end{bmatrix}
=
\begin{bmatrix} 
g_1&g_2&g_3&g_4&g_5
\end{bmatrix}
\otimes
\begin{bmatrix} 
-\infty&b&-\infty&-\infty&-\infty\\
a&-\infty&b&-\infty&-\infty\\
-\infty&a&-\infty&b&-\infty\\
-\infty&-\infty&a&-\infty&b\\
-\infty&-\infty&-\infty&a&-\infty

\end{bmatrix}
$$
具体地，假设有矩阵 $A$ 和 $B$，我们定义 $C=A\otimes B$ 为
$$
C_{i,j} = \max_{k} \{ A_{i,k} + B_{k,j} \}
$$

MAX-PLUS 有结合律，考虑倍增维护，做完了。
:::info[一些细节的东西]
MAX-PLUS 矩阵乘法并没有交换律，所以我们要维护正反两个倍增数组。

注意矩阵的初始化。
:::
设我们是 $k \times k$ 的矩阵，这里 $k=5$ 且 $n$、$q$ 同阶。时间复杂度和空间复杂度均为 $O(k^3 n\log n)$。

:::info[code&rec]
[rec 。](https://www.luogu.com.cn/record/302279801)
```cpp

#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long 
#define pii pair<int,int>
using namespace std;
namespace IO{
	char buf[1<<20],*p1=buf,*p2=buf;
	inline char gc(){return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++;}
	inline void read(int &x){ 
		x=0;char c=gc();
		while(c<'0'||c>'9')c=gc();
		while(c>='0'&&c<='9')x=x*10+(c-'0'),c=gc();
	}
	char obuf[1<<20];int p3=0;
	inline void flush(){fwrite(obuf,1,p3,stdout);p3=0;}
	inline void write(int x,bool tag){
		if(x < 0){
			obuf[p3++] = '-';
			x = -x;
		}
		int stk[20],top=0;
		if(x==0)stk[++top]=0;
		while(x)stk[++top]=x%10,x/=10;
		while(top)obuf[p3++]=stk[top--]+'0';
		if(tag)obuf[p3++]='\n';
		else obuf[p3++]=' ';
		if(p3>=(1<<19))flush();
	}
}
using IO::read;// I'm a cache miss making machine !
using IO::write;
//__gnu_pbds::tree<int ,__gnu_pbds::null_type ,less<int >,__gnu_pbds::rb_tree_tag,__gnu_pbds::tree_order_statistics_node_update>;
constexpr int N=100000+5,W=1e9,lgn=17,B=120,INF=2e14;
int n;
vector<int >ve[N];
struct Matrix{
	int matrix[5][5];
	Matrix(){
		for(int i=0;i<5;++i){
			for(int j=0;j<5;++j){
				matrix[i][j]=-INF;
			}
		}
	}
	Matrix operator*(const Matrix &a){
		Matrix b;
		for(int i=0;i<5;++i){
			for(int j=0;j<5;++j){
				b.matrix[i][j]=-INF;
			}
		}
		for(int i=0;i<5;++i){
			for(int j=0;j<5;++j){
				for(int k=0;k<5;++k){
					b.matrix[i][j]=max(b.matrix[i][j],matrix[i][k]+a.matrix[k][j]);			
				}
			}
		}
		return b;
	}
};
Matrix base[N];
pii arr[N];
pair<Matrix,Matrix> st[N][18];
int fa[N][18],dep[N],q;
void dfs1(int x,int f,int depp){
	dep[x]=depp;
	fa[x][0]=f;
	st[x][0].first=base[x];
	st[x][0].second=base[x];
	for(int i=1;i<=lgn;++i){
		fa[x][i]=fa[fa[x][i-1]][i-1];
		if(fa[x][i-1]){
			st[x][i].first=st[x][i-1].first*st[fa[x][i-1]][i-1].first;
			st[x][i].second=st[fa[x][i-1]][i-1].second*st[x][i-1].second;
		}
	}
	for(auto i:ve[x]){
		if(i!=f){
			dfs1(i,x,depp+1);
		}
	}
}
int kth_fa(int x,int k){
	for(;k;){
		int i=(k&-k);
		i=__lg(i);
		x=fa[x][i];
		k-=(1<<i);
	}
	return x;
}
int lca(int a,int b){
	if(dep[a]<dep[b])swap(a,b);
	a=kth_fa(a,dep[a]-dep[b]);
	if(a==b)return a;
	for(int i=lgn;i>=0;--i){
		if (fa[a][i]!=fa[b][i]){
			a=fa[a][i];
			b=fa[b][i];
		}
	}
	return fa[a][0];
}
void sol(){
	cin>>n>>q;
	for(int i=1;i<=n;++i){
		cin>>arr[i].first;
		
	}
	for(int i=1;i<=n;++i){
		cin>>arr[i].second;
		for(int j=0;j<5;++j){
			for(int k=0;k<5;++k){
				base[i].matrix[j][k]=-INF;
			}
		}
		int a=arr[i].first,b=arr[i].second;
		base[i].matrix[0][1]=b;
		base[i].matrix[1][0]=a;
		base[i].matrix[1][2]=b;
		base[i].matrix[2][1]=a;
		base[i].matrix[2][3]=b;
		base[i].matrix[3][2]=a;
		base[i].matrix[3][4]=b;
		base[i].matrix[4][3]=a;
	}
	for(int i=1;i<n;++i){
		int a,b;
		cin>>a>>b;
		ve[a].push_back(b);
		ve[b].push_back(a);
	}

	dfs1(1,0,0);
	dep[0]=-1;
	while(q--){
		int a,b;
		cin>>a>>b;
		int c=lca(a,b);
		Matrix ans1,ans2;
		ans1.matrix[0][1]=arr[a].first,ans1.matrix[0][3]=arr[a].second;
		a=fa[a][0];
		int dis=dep[a]-dep[c]+1;
		for(;dis;){
			int lowbit=(dis&-dis);
			ans1=ans1*st[a][__lg(lowbit)].first;
			dis-=lowbit;
			a=fa[a][__lg(lowbit)];
		}
		if(b!=c){
			dis=dep[b]-dep[c]-1;
			ans2=base[b];
			b=fa[b][0];
			for(;dis;){
				int lowbit=(dis&-dis);
				ans2=st[b][__lg(lowbit)].second*ans2;
				dis-=lowbit;
				b=fa[b][__lg(lowbit)];
			}
			ans1=ans1*ans2;
		}
		cout<<max({ans1.matrix[0][0],ans1.matrix[0][1],ans1.matrix[0][2],ans1.matrix[0][3],ans1.matrix[0][4]})<<'\n';
	}
	

}

signed main(){
	//freopen("harmonija.in","r",stdin);
	//freopen("harmonija.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t=1,c=0;
	//cin>>t;
	while(t--){
		sol();
	}
	//IO::flush();
	return 0;
}
```

:::
