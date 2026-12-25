很不一般的好题，感觉有很多比较难搞的点啊，尽量讲得清楚一点吧。

#### 在阅读本题解之前，您需要知道：

1. dfn 序（很多大佬说是 dfs 序，不太明白啊，错了踢我，不影响正确性）。
1. 多重背包及其优化（单调队列或者二进制分解）。
2. 点分治。

首先发现一个性质，就是最终选的所有点在树上一定处于同一个联通块里面，根据题意可得。

我们可以考虑去钦定一个根，规定这个根必须被选，可以用 dp 求出此时的最大答案。具体的，对于这棵有根树的任意节点 $cur$ 而言，有两种情况：

- 如果不选它，那么它的子树里的所有点都不能被选（因为它一定在它后代节点和根的路径上），我们跳到下一个可以考虑的点。
- 如果选它，进入子树中递归求解。

转移显然是一个树上多重背包，设 $dp_{i,j}$ 表示以 $i$ 为根 $i$ 的子树中花费 $j$ 元的最大收益，但是我们发现，不太好啊，正常树形 dp 可以做到 $\Theta(nm)$ 的原因是有子树大小的限制，但是我们这个 dp 状态显然是基于值域而言的啊，所以上下界优化子虚乌有了，复杂度直接 $\Theta(nm^2)$ 已经爆了。而我们肯定没办法更改 dp 数组的意义，只能从优化角度考虑了。

一个常见的技巧是，我们树上背包是劣于序列背包的，所以对于这类问题，可以想办法把它拍成序列上的问题。注意到一个根以及它的后代节点的时间戳在 dfn 序列上一定是连续的一段，可以由此入手。

稍微更改一下 dp 数组的意义，设 $dp_{i,j}$ 表示 dfn 序列上已经枚举完 $[i,n]$ 的点，用了 $j$ 元的最大收益。

那么我们讨论的两中情况可以转化为：
- 如果跳出子树，由 $dp_{i,j}$ 继承 $dp_{i+sz_i,j}$（$sz$ 是子树大小，$i+sz_i$ 即为枚举完点 $i$ 的子树后下一个点的 dfn 序）。
- 如果进入子树，那么 $dp_{i,j}$ 将从 $dp_{i+1,k}$ 转化过来，由于是序列上，可以单调队列优化多重背包（注意至少拿 $1$ 个）。

最后我们要求的答案就是最大的 $dp_{1,j}$（根节点的 dfn 序是 $1$）。复杂度是 $\Theta(nm)$ 的。

但是这里有一个小疑问，首先最优性是可以保证的，但是为啥这样更新出来的 $dp_{1,j}$ 最大的时候能保证取的点在树上一定是一个满足条件的连通块啊？

~~考虑抽象~~，对于一个以 $1$ 开头的序列，如果截止到一个位置 $i$，使得对任意的 $j\in[1,i-1]$，$dp_j$ 都是由 $dp_{j+1}$ 更新过来的话，取的这些点显然构成一个联通块。

那么 $i$ 就是像第一种情况一样，是从子树之外跳着转移过来的，我们注意到，转移时的 $i+siz_i$ 这个点在树上一定是 $i$ 的某位祖先的儿子，不明白可以考虑一下 dfs 的过程。注意 $i$ 的祖先必定属于 $[1,i-1]$，肯定已经在连通块里，那么 $i+sz_{i}$ 肯定也能并到这个连通块里面。

接下来就变成证明以 $i+sz_i$ 开头的序列是否满足条件了，数学归纳一下即可得证。

再想一想，发现，我靠，要是每次去枚举根，是 $\Theta(n^2m)$ 的，一样爆啊，所以再去考虑优化枚举的过程，发现可以点分治，每次枚举重心，以重心为根跑一次上面过程，优化到对数级，正确性肯定是毋庸置疑的吧。

整体复杂度 $\Theta(nm\log n)$。要是二进制优化会多一只 $\log$。

还有一些细节，看代码吧：


```cpp
namespace melo {
	inline void add (int u ,int v) {
		e[++ tot].nxt = head[u] ;
		head[u] = tot ;
		e[tot].to = v ;
	}
	inline void get_wei (int cur ,int fa) {
		sz[cur] = 1 ;
		int maxsz = 0 ;
		for (int i = head[cur] ;i ;i = e[i].nxt) {
			int nex = e[i].to ;
			if (nex == fa || del[nex]) 
				continue ;
			melo :: get_wei (nex ,cur) ;
			sz[cur] += sz[nex] ;
			maxsz = max (maxsz ,sz[nex]) ;
		}
		maxsz = max (maxsz ,nowsz - sz[cur]) ;
		if (minsz > maxsz) {
			rt = cur ;
			minsz = maxsz ;
		}
	} // 简单的找重心过程，rt 开全局变量
	inline void pre (int cur ,int fa) {
		inf[++ cnt] = cur ,sz[cur] = 1 ;
		for (int i = head[cur] ;i ;i = e[i].nxt) {
			int nex = e[i].to ;
			if (nex == fa || del[nex]) 
				continue ;
			melo :: pre (nex ,cur) ;
			sz[cur] += sz[nex] ;
		}
		return (void) (r[cur] = cnt) ;
	} // dfn 序，r 数组就是这棵树最大的那个 dfn 序
	inline void div (int cur) {
		melo :: get_wei (cur ,0) ; // 找到重心
		cnt = 0 ;
		melo :: pre (rt ,0) ; // 以重心为根，重新预处理
		del[rt] = true ; 
		int frt = 0 ,tail = -1 ;
		memset (dp[cnt + 1] ,0 ,sizeof dp[cnt + 1]) ; // 一定要赋值
		for (int i = cnt ;i ;i --) {
			int v = inf[i] ;
			f (j ,0 ,m ,1) 
				dp[i][j] = dp[r[v] + 1][j] ; // r[v] + 1 即是 v + sz[v]
			memcpy (g ,dp[i + 1] ,sizeof g) ; // 副本
			f (j ,0 ,c[v] - 1 ,1) {
				frt = 0 ,tail = -1 ;
				f (k ,0 ,(m - j) / c[v] ,1) {
					while (frt <= tail && k - q[frt] > d[v]) 
						frt ++ ;
					if (frt <= tail) // 判断一下是否可以更新 
						dp[i][j + k * c[v]] = max (dp[i][j + k * c[v]] ,g[j + q[frt] * c[v]] + (k - q[frt]) * w[v]) ; 
					while (frt <= tail && g[j + q[tail] * c[v]] - w[v] * q[tail] <= g[j + k * c[v]] - w[v] * k) 
						tail -- ;
					q[++ tail] = k ;
				}
			}
		}
		f (i ,0 ,m ,1)
			ans = max (ans ,dp[1][i]) ;
		for (int i = head[rt] ;i ;i = e[i].nxt) {
			int nex = e[i].to ;
			if (del[nex]) 
				continue ;
			nowsz = sz[nex] ,minsz = 0x7f7f7f7f ;
			melo :: div (nex) ;
		} // 拆树的过程
	}
} 
signed main () {
	read (t) ;
	while (t --) {
		read (n ,m) ;
		nowsz = n ,minsz = 0x7f7f7f7f ;
		f (i ,1 ,n ,1) 
			read (w[i]) ;
		f (i ,1 ,n ,1) 
			read (c[i]) ;
		f (i ,1 ,n ,1) 
			read (d[i]) ;
		f (i ,1 ,n - 1 ,1) {
			int u ,v ;
			read (u ,v) ;
			melo :: add (u ,v) ;
			melo :: add (v ,u) ;
		}
		melo :: div (1) ;
		cout << ans << '\n' ;
		f (i ,1 ,n ,1)
			w[i] = c[i] = d[i] = 0 ;
		mem (head) ,mem (q) ,mem (del) ,mem (dp) ;
		tot = rt = ans = 0 ;
	}
	return 0 ;
}
```
彩蛋：附避雷小指北。

如果你的单调队列是这么写的：


```cpp
f (j ,0 ,c[v] - 1 ,1) {
	frt = 0 ,tail = -1 ;
	f (k ,0 ,(m - j) / c[v] ,1) {
		while (frt <= tail && k - q[frt] > d[v]) 
			frt ++ ;
		while (frt <= tail && g[j + q[tail] * c[v]] - w[v] * q[tail] <= g[j + k * c[v]] - w[v] * k) 
			tail -- ;
		q[++ tail] = k ;
		if (q[frt] != k)
			dp[i][j + k * c[v]] = max (dp[i][j + k * c[v]] ,g[j + q[frt] * c[v]] + (k - q[frt]) * w[v]) ;
	}
}
```
会挂，可以发现是先弹还是先更新有区别，如果选择先弹再判断，可能会出现，$k$ 前面其实有符合条件的情况，只不过没有那么优，你给它全扔了，于是你错失了更新的机会。

感觉写的挺细的，给个赞和评论不过分吧？
