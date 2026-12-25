:::info[题目基本信息]
省选/NOI-

考察：倍增，（优化建图）。

一个平面坐标系中初始时有两个点，坐标给定，且两点间有一条道路，长度为两点的欧几里得距离。
现在你要进行 $ Q $ 次操作，操作分为两种：

1. 新增一个点，坐标为 $(x,y)$，同时会向 $ a,b $ 两点连欧几里得距离长度的边，保证在这次操作之前 $ a,b $ 两点之间已有边直接相连。
2. 查询 $ s,t $ 两点最短路，保证 $ s,t $ 在这次操作前已存在。

数据范围：
- $ 1\le Q\le 10^5 $
- $ 1\le x,y\le 10^6 $
- 保证点的坐标两点互不相同
:::
从 LCA Project 来的，赛时一车人被创飞了。

按前两档暴力的思路直接在原图上跑最短路是没有前途的（至少我没观察出什么原图最短路的性质）。

观察到建图操作是一条已有的边延伸出两条新边，这很像树形结构啊。于是考虑边转点，每一次新增操作相当于增加两个儿子。我们可以在每个点上记录原边两个端点的信息，倍增时记录 $ 2 \times 2 $ 种状态并在 LCA 处合并。

我是离线写的，听说在线的写法要用一坨指针……

倍增复杂度预处理 $ \mathcal{O}(n\log n) $ 查询 $ \mathcal{O}(\log n) $，总复杂度  $ \mathcal{O}((n+q)\log n) $， 这里 $ n $ 表示新树总结点数，$ q $ 表示查询次数。

代码实现在注释里有说明。

AC code：
```cpp
#include <bits/stdc++.h> 
#define pb push_back 
using namespace std;
bool ST;

const int N = 1e5 + 5;

struct node{
	long double w[2][2];
	node operator* (const node &T)const{
		node cur;for (int p = 0;p < 2;++p) for (int q = 0;q < 2;++q) cur.w[p][q] = 1e18;
		for (int i = 0;i < 2;++i)
			for (int k = 0;k < 2;++k) if (w[i][k] != 1e18)//在f[u][i-1]走编号较小的点还是编号较大的
				for (int j = 0;j < 2;++j) cur.w[i][j] = min(cur.w[i][j],w[i][k] + T.w[k][j]);
		return cur;
	}//让代码更简洁。注：该计算不满足交换律
}g[N << 1][25];//倍增计算数组

node sol(node X){swap(X.w[0][1],X.w[1][0]);return X;}

map<pair<int,int>,int> mp;//{fst,snd}->原图边的编号
int T,n = 2,m = 1,Q,s[N],t[N],x[N],y[N],dep[N << 1],fst[N << 1],snd[N << 1];//fst：边端点中编号较小的，snd：边端点中编号较大的
int f[N << 1][25];//倍增父亲的
vector<int> gr[N << 1];//存树

long double dist(int a,int b){return sqrt(1.0 * (x[a] - x[b]) * (x[a] - x[b]) + 1.0 * (y[a] - y[b]) * (y[a] - y[b]));}//欧几里得距离计算

//树上预处理
void dfs(int u){
	if (u != 1){
		g[u][0].w[0][0] = dist(fst[u],fst[f[u][0]]),g[u][0].w[0][1] = dist(fst[u],snd[f[u][0]]);
		g[u][0].w[1][0] = dist(snd[u],fst[f[u][0]]),g[u][0].w[1][1] = dist(snd[u],snd[f[u][0]]);
	}for (int i = 1;i <= 17;++i){
		if (!f[u][i - 1] || !f[f[u][i - 1]][i - 1]) continue;//防止g出现一些奇怪的边界
		f[u][i] = f[f[u][i - 1]][i - 1];
		g[u][i] = g[u][i - 1] * g[f[u][i - 1]][i - 1];
	}for (auto v : gr[u]){
		f[v][0] = u,dep[v] = dep[u] + 1;
		dfs(v);
	}
}

long double qry(int X,int Y,int key){
	node A,B;
    for (int i = 0;i < 2;++i)
      for (int j = 0;j < 2;++j) A.w[i][j] = B.w[i][j] = (i == j ? 0 : 1e18);
    //初始原图边边界

    //从深向浅跳
	for (int i = 17;~i;--i){
		if (f[X][i] && dep[f[X][i]] >= dep[Y]){
			A = A * g[X][i];
			X = f[X][i];
		}
	}for (int i = 17;~i;--i){
		if (f[Y][i] && dep[X] <= dep[f[Y][i]]){
			B = B * sol(g[Y][i]);//由于路径是s[i]->t[i]所以w[0][1]和w[1][0]会反过来
			Y = f[Y][i];
		}
	}long double cur = 1e18;
	if (X != Y){
		for (int i = 17;~i;--i){
			if (f[X][i] && f[Y][i] && f[X][i] != f[Y][i]){
				A = A * g[X][i],B = B * sol(g[Y][i]);
				X = f[X][i],Y = f[Y][i];
			}
		}if (X / 2 == Y / 2) cur = A.w[key][1] + B.w[1][1];//若X,Y已然有点重合
		A = A * g[X][0] * sol(g[Y][0]) * B;
	}else A = A * B;
	return min(cur,A.w[key][1]);
}

bool ED;
signed main(){
	freopen("kap.in","r",stdin);
	freopen("kap.out","w",stdout);
	ios_base::sync_with_stdio(false); cin.tie(0);
	mt19937 rnd(time(0));
    
    cout << fixed << setprecision(6);
    cin >> x[1] >> y[1] >> x[2] >> y[2] >> T;fst[1] = 1,snd[1] = 2,mp[{1,2}] = 1;
    while (T--){
    	char ch;cin >> ch;
    	if (ch == 'd'){
    		int A,B,v;++n;
    		cin >> x[n] >> y[n] >> A >> B;
    		if (A > B) swap(A,B);
    		v = mp[{A,B}],mp[{A,n}] = ++m,fst[m] = A,snd[m] = n;
    		mp[{B,n}] = ++m,fst[m] = B,snd[m] = n;
    		gr[v].pb(m - 1);gr[v].pb(m);
    	}else{
    		++Q;
    		cin >> s[Q] >> t[Q];
          //顷定路径从编号较小的走向编号较大的
    		if (s[Q] > t[Q]) swap(s[Q],t[Q]);
    	}
    }dfs(1);
    for (int i = 1;i <= Q;++i){
    	long double res = 1e18;
    	if (s[i] == t[i]) res = 0;
    	else if (s[i] == 1 && t[i] == 2) res = dist(1,2);
    	else if (s[i] == 1){
    		for (int p = 0;p < 2;++p) res = min(res,qry(1,(t[i] - 2) * 2 + p,0));//1是边{1,2}中编号较大的
    	}else if (s[i] == 2){
    		for (int p = 0;p < 2;++p) res = min(res,qry(1,(t[i] - 2) * 2 + p,1));//2是边{1,2}中编号较大的
    	}else{
    		for (int p = 0;p < 2;++p) for (int q = 0;q < 2;++q) 
    			res = min(res,qry((s[i] - 2) * 2 + p,(t[i] - 2) * 2 + q,1));//走LCA上编号较大的点显然更优
    	}cout << res << '\n';
    }
    
    cerr << "time used: " << 1.0 * clock() / CLOCKS_PER_SEC * 1000 << "ms\n";
    cerr << "memory used: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}

```
