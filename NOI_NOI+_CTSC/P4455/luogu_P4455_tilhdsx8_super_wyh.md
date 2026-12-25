双倍经验。
# 前置知识
## 行列式求值
首先利用高斯消元，削成一个三角矩阵。

然后行列式的值就是对角线上的数字乘起来。
## 基尔霍夫矩阵求无向图生成树数量

- 对于一个含有 $n$ 个点的无向图 $G$。
- 我们定义度数矩阵 $D(G)$ 和定理邻接矩阵 $E(G)$ 为：

$
D(G)_{ij} = \begin{cases}
  0&i\ne j \\
  \texttt{和节点}\space i\space\texttt{有关的边权和}&i=j
\end{cases}
\\
E(G)_{ij} = \begin{cases}
  i,j \space \texttt{之间所有的边权和}&i\ne j \\
  0&i=j
\end{cases}
\\
$
若是无权图，边权视为 $1$。
$
\color{black}
\\
D(G)_{ij} = \begin{cases}
  0&i\ne j \\
  \texttt{节点} \space i\space  \texttt{的度数}&i=j
\end{cases}
\\
E(G)_{ij} = \begin{cases}
  i,j \space \texttt{之间的边数}&i\ne j \\
  0&i=j
\end{cases}
$
- 最后求 $L(G)=D(G)-E(G)$ 的 **$n-1$ 阶子矩阵行列式**。


## 基尔霍夫矩阵求有向图生成外向树（叶向）数量/权值和

$
D_{ij} = \begin{cases}
  0&i\ne j \\
  \texttt{连向} \space i \space \texttt{的边权和}&i=j
\end{cases}
\\
E(G)_{ij} = \begin{cases}
  \texttt{从} \space i \space \texttt{连向} \space j \space \texttt{的边权和}&i\ne j \\
  0&i=j
\end{cases}
\\
$
若是无权图，边权视为 $1$。
$
\\
D_{ij} = \begin{cases}
  0&i\ne j \\
  \texttt{点} \space i \space \texttt{的入度}&i=j
\end{cases}
\\
E(G)_{ij} = \begin{cases}
  \texttt{从} \space i\space  \texttt{连向} \space j \space \texttt{的边数}&i\ne j \\
  0&i=j
\end{cases}
$

最后求 $L(G,r)=D_{in}-E$ 求 $L(G,r)$ 的去掉**第 $r$ 行第 $r$ 列（$r$ 为根节点）的 $n-1$ 阶行列式**。

## 基尔霍夫矩阵求有向图生成内向树（根向）数量/权值和

$
D_{ij} = \begin{cases}
  0&i\ne j \\
  \texttt{从}\space i \space \texttt{出发的边权和}&i=j
\end{cases}
\\
E(G)_{ij} = \begin{cases}
  \texttt{从} \space i\space  \texttt{连向} \space j \space \texttt{的边权和}&i\ne j \\
  0&i=j
\end{cases}
\\
$
若是无权图，边权视为 $1$。
$
\\
D_{ij} = \begin{cases}
  0&i\ne j \\
  \texttt{点} \space i \space \texttt{的出度}&i=j
\end{cases}
\\
E(G)_{ij} = \begin{cases}
  \texttt{从}\space i\space \texttt{连向}\space j \space \texttt{的边数}&i\ne j \\
  0&i=j
\end{cases}
$

最后求 $L(G,r)=D_{out}-E$ 求 $L(G,r)$ 的去掉**第 $r$ 行第 $r$ 列（$r$ 为根节点）的 $n-1$ 阶行列式**。
# 思路
构造行列式矩阵，由于最后的行列式矩阵边长是 $n-1$ 的，所以优先进行 $n\leftarrow n-1$。

我们设一开始的矩阵为 $a$。

**因为 $n$ 减 $1$ 了，所以 $u,v$ 也要减 $1$**。

然后每次连边，因为是外向树，所以连一次就行。

记住！这题没有权值，那么权值为 $1$。并且用户 $a$ 可以看到用户 $b$ 发送的信息，所以要反向连边。
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=1e4+7;
const double eps=1e-8;
const int N=305;
ll qpow(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans%mod;
}
ll inv(ll x){
	return qpow(x,mod-2);
}
int n,m,t;
ll a[N][N];
ll det(){
	ll ans=1;
	for(int i=1; i<=n; i++){
		int sid=-1;
		for(int j=i; j<=n; j++){
			if(abs(a[j][i])){
				sid=j;
				break;
			}
		}
		if(sid==-1) continue;
		if(sid!=i){
			for(int j=1; j<=n; j++){
				swap(a[sid][j],a[i][j]);
			}
			ans=-ans;
		}
		for(int j=i+1; j<=n; j++){
			ll t=a[j][i]*inv(a[i][i])%mod;
			for(int k=1; k<=n; k++){
				a[j][k]=(a[j][k]-a[i][k]*t%mod+mod)%mod;
			}
		}
	}
	for(int i=1; i<=n; i++) (ans*=a[i][i])%=mod;
	return (ans+mod)%mod;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	t=1;
	n--;
	while(m--){
		int u,v,w=1;
		cin>>u>>v;
		u--;
		v--;
		swap(u,v);
		(a[v][v]+=w)%=mod;
		(((a[v][u]-=w)%=mod)+=mod)%=mod;
		if(!t){
			swap(u,v);
			(a[v][v]+=w)%=mod;
			(((a[v][u]-=w)%=mod)+=mod)%=mod;
		}
	}
	cout<<det();
 	return 0;
}
```
