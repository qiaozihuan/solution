[题目链接](https://www.luogu.com.cn/problem/P13795)

## 题意简述

给定 $k$ 和一个 $1 \sim n$ 的排列 $a_1,a_2,\ldots,a_n$，每次操作选择两个下标 $i,j$ 满足 $1\le i < j\le n$ 并交换 $a_i,a_j$。求恰好经过 $k$ 次操作后排列变为 $1,2,\ldots,n$ 的操作序列数。两种方案不同当且仅当存在某次交换操作，选择的 $i,j$ 不同。

## 方向

求方案数一般有组合数学或 DP 两种思路。在本题中，由于操作的选择会影响后续状态，操作间相互依赖，难以直接用组合数学计数，故考虑使用动态规划。

## 暴力

考虑 $n$ 较小时如何处理。此时 $n!$ 不大，排列的总数在可接受范围内。

枚举所有 $n$ 阶排列 $p$，通过康托展开或哈希将每个排列 $p$ 双射到 $[1,n!]$ 中唯一的编号 $id_p$。假设对排列 $p$ 中某两个位置交换后得到新排列 $q$，此时即从状态 $id_p$ 转移到 $id_q$。

设计状态：$dp_{i,j}$ 表示已经交换 $i$ 次且当前排列编号为 $j$ 的方案方案数。转移如下：
$$
dp_{i-1,id_p} \to dp_{i,id_q}
$$
此时的复杂度为 $O(T\cdot k\cdot n!\cdot n^2)$。

## 小优化

本题有个关键性质：所有询问 $n$ 是相同的，因此每次询问的目标状态均为升序排列 $1,2,\ldots,n$。

注意到交换操作可逆，将转移方向反转，相当于从目标状态出发，从后往前执行交换，求 $k$ 次交换后变为输入的排列的方案数。在所有询问前预处理一次反向 dp，询问时可直接查表，复杂度可消去一个 $T$，但依然无法通过。

## 思考

这个做法的瓶颈在于状态数过多。把每种排列当成一个状态，总状态数为 $n!$。这在 $n=5$ 时就已达 $120$，而 $n=30$ 时远超可接受范围。

这启示我们需要寻找等价类，将本质相同的排列合并成一个状态。

**关键观察**：对所有 $i$，从 $i$ 向 $p_i$ 连一条有向边，建成的图为若干个不相交的环。

为什么能想到这一步？在模拟样例时，发现将排列变成升序的**最少交换次数**为 $n$ 减去环的数量，这提示我们要往环的方向思考。

进一步分析每次交换操作对环结构的影响。假设交换位置 $i,j$：

- 若 $i,j$ 在同一个环中，原来的环为 $i\to p_i\to A\to j\to p_j\to B\to i$，其中 $A$ 和 $B$ 表示两个部分（可能为空）。交换后，变为 $i\to p_j\to B\to i$ 和 $j\to p_i\to A\to j$，**即把大环拆分成两个小环**；
- 若 $i,j$ 处于两个不同的环，可考虑将上面的过程反过来，交换后会**将两个小环合并成一个大环**。

由上文分析可知，操作的结果只取决于交换前后环的长度，与环上具体元素无关。如果两个排列建出的图上，每种长度的环的数量都是相同的，这两个排列在后续操作中的转移方式完全一致，可视为同一状态。

用数组统计每种长度的环的数量。算出数组的哈希值并手写 `unordered_map` 可维护排列对应状态的编号。

```cpp
void Calc(int x,int y){ // 枚举到长度为x的环，目前已经出现了y个点
	if(x==31){ tot+=(y==30); return; }
	for(int i=0;y+i*x<=30;++i) Calc(x+1,y+x*i); // i枚举长度x的环的个数
}
```

上面这段代码的结果显示，$n=30$ 时，不同的状态总数最多为 $5604$。

对于状态间的转移，暴力枚举每个环所有可能的拆分并计算转移系数。注意，因为一个状态可能通过几种方式，都能够得到另一个状态（例如有几个长度相同的环，拆哪个都可以），所以要使用一个二维数组统计**转移系数之和**并一次转移完，否则转移数量会很多。以下是实现这一步的代码：

```cpp
using G=array<int,32>;
unordered_map<G,int,CMP> id;
void dfs(G v){ G w;
	rep(i,2,n){ if(!v[i]) continue; //枚举拆分
		rep(j,1,i/2){ 
			w=v; w[i]--; w[j]++; w[i-j]++; //将i拆成j与(i-j)
			if(id.find(w)==id.end()){
				id[w]=++m; dfs(w); //新状态，需要进一步计算
			}
			if(j^(i-j)) Add(f[id[v]][id[w]],i*v[i]); //有v[i]个长度均为i的环，每个环都有i种转移
			else Add(f[id[v]][id[w]],(i>>1)*v[i]); //每个环由于对称性只有(i/2)种转移
		}
	}
	rep(i,1,n){ if(!v[i]) continue; //枚举合并
		if(v[i]>1){ w=v; w[i]-=2; w[i*2]++; //单独处理长度相同的环合并的情况
			if(id.find(w)==id.end()){
				id[w]=++m; dfs(w); //新状态
			}
			Add(f[id[v]][id[w]],1ll*v[i]*(v[i]-1)/2%mod*i*i%mod); //选出两个长度i的环并在其中各选一点
		}
		rep(j,i+1,n){ if(!v[j]) continue; 
			w=v; w[i]--; w[j]--; w[i+j]++; //i和j合成一个(i+j)的大环
			if(id.find(w)==id.end()){
				id[w]=++m; dfs(w); //还是新状态
			}
			Add(f[id[v]][id[w]],1ll*v[i]*v[j]%mod*i*j%mod); //在长度i,j的环中分别找一个并选择环上一点
		}
	}
}
```

随后，枚举两个状态 $i,j$，将转移存进 `vector` 当中方便后续查询。

```cpp
rep(i,1,m) rep(j,1,m){ if(!f[i][j]) continue;
    e[j].push_back(make_pair(i,f[i][j])); /*++tot;*/
} /*cout<<tot;*/
```

上面 $tot$ 即转移的总数，经实验最大为 $96594$。这里将 $i,j$ 互换是因为预处理的转移是反过来的。

设计类似的 dp：令 $dp_{i,j}$ 为交换 $i$ 次，状态编号为 $j$ 的方案数即可。

整体有以下几个重要步骤：

- 枚举状态和转移系数，复杂度为 $O(M\cdot n^2)$；
- 统一转移，复杂度 $O(M^2)$；
- dp，复杂度 $O(K\cdot L)$；
- 处理询问，复杂度 $O(T\cdot n)$。

其中 $M$ 为状态总数，$K$ 为最大操作次数，$L$ 为转移数，$T$ 为询问数。

## 完整代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define pa pair<int,int>
#define Clear(p) p.fill(0)
#define rep(i,x,y) for(int i=(x);i<=(y);i++)
#define REP(i,x,y) for(int i=(x);i>=(y);i--)
#define fastIO ios::sync_with_stdio(0),cin.tie(0),cout.tie(0)
using G=array<int,32>;
using ll=long long;
using ull=unsigned long long;
const int N=32;
const int K=1003;
const int M=5610;
const int P=19260817;
const int mod=1e9+7;
int T,n,m,k,a[N],fa[N],sz[N];
ll f[M][M],dp[K][M]; //f数组记录转移系数和
vector<pa> e[M]; //记录转移
void Add(ll &x,ll y){ x=(x+y)%mod; }
int Find(int x){ if(x==fa[x]) return x;
	return fa[x]=Find(fa[x]); //并查集
}
struct CMP{
	ull operator()(G _)const { ull Hash=0;
		rep(i,1,n) Hash=Hash*P+_[i]; //手写哈希
		return Hash;
	}
};
unordered_map<G,int,CMP> id; //id存储的是某个数组的状态编号
void dfs(G v){ G w;
	rep(i,2,n){ if(!v[i]) continue; //枚举拆分
		rep(j,1,i/2){ 
			w=v; w[i]--; w[j]++; w[i-j]++; //将i拆成j与(i-j)
			if(id.find(w)==id.end()){
				id[w]=++m; dfs(w); //新状态，需要进一步计算
			}
			if(j^(i-j)) Add(f[id[v]][id[w]],i*v[i]); //有v[i]个长度均为i的环，每个环都有i种转移
			else Add(f[id[v]][id[w]],(i>>1)*v[i]); //每个环由于对称性只有(i/2)种转移
		}
	}
	rep(i,1,n){ if(!v[i]) continue; //枚举合并
		if(v[i]>1){ w=v; w[i]-=2; w[i*2]++; //单独处理长度相同的环合并的情况
			if(id.find(w)==id.end()){
				id[w]=++m; dfs(w); //新状态
			}
			Add(f[id[v]][id[w]],1ll*v[i]*(v[i]-1)/2%mod*i*i%mod); //选出两个长度i的环并在其中各选一点
		}
		rep(j,i+1,n){ if(!v[j]) continue; 
			w=v; w[i]--; w[j]--; w[i+j]++; //i和j合成一个(i+j)的大环
			if(id.find(w)==id.end()){
				id[w]=++m; dfs(w); //还是新状态
			}
			Add(f[id[v]][id[w]],1ll*v[i]*v[j]%mod*i*j%mod); //在长度i,j的环中分别找一个并选择环上一点
		}
	}
}
void Main(){ int fx,fy; G tmp; Clear(tmp);
	rep(i,1,n){ cin>>a[i],fa[i]=i,sz[i]=1; }
	rep(i,1,n){ fx=Find(i),fy=Find(a[i]);
		if(fx^fy){ fa[fx]=fy; sz[fy]+=sz[fx]; } //合并i与a[i]
	}
	rep(i,1,n){ if(Find(i)^i) continue;
		tmp[sz[i]]++; //初始状态数组
	}
	cout<<dp[k][id[tmp]]<<"\n"; //直接输出
}
signed main(){ fastIO; cin>>n>>k>>T;
	G tmp; Clear(tmp); tmp[n]=1; // 从 只有一个长度为n的环 开始考虑
	id[tmp]=++m; dfs(tmp); Clear(tmp);
	rep(i,1,m) rep(j,1,m){ if(!f[i][j]) continue; //系数为0的忽略
		e[j].push_back(make_pair(i,f[i][j])); //将转移丢进vector
	}
	tmp[1]=n; // 目标状态tar对应n个长为1的环
	dp[0][id[tmp]]=1;
	rep(i,1,1000){
		rep(j,1,m){
			for(pa A:e[j]){
				Add(dp[i][A.first],1ll*dp[i-1][j]*A.second%mod); //反向转移，记得乘以系数
			}
		}
	}
	while(T--) Main();
    return 0;
}
```

如有错误或建议，欢迎通过评论或私信指出！
