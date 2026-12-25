~~没想到刚学完点分治就被机房 dalao 拉来做黑提了（悲）~~

我们可以枚举当前 $root$ 的子树，找出模式串的前缀和后缀，再更新答案即可。这就是点分治。

一些细节：

- 本题使用字符串。而字符串的比较是 $O(n)$ 的。所以我们要使用 **字符串哈希**。

- 点分治把 $root$ 设为重心时才能做到 $O(n \log n)$。

- 在点分治的时候，我们定义 $pre_i$ 是经过节点数为 $i$ 的合法前缀的个数，$suf_i$ 是经过节点数为 $i$ 的合法后缀个数。每次分治我们都保存 $root$ 到当前节点组成的字符串 $\text{hash}$ 值，判断是否合法。如果合法，就令 $m+1$（$+1$ 是因为此时 $root$ 会被算两遍）减去 这个字符串的长度 $=len$。如果长度等于 $len$ 的字符串在以前有出现，那么就加上出现的次数。最后再更新 $pre_i$ 和 $suf_i$。

- 但是有时候路径长度会大于 $m$，那我们该怎么办呢？首先，我们可以让这个字符串的前缀和后缀一直重复它本身，直到长度大于等于 $m$ 再进行哈希。这样任何合法路径的 $\text{hash}$ 值都可以查到。然后我们在处理时，对于一条路径，如果长度大于 $m$，就直接模 $m$ 即可。

- 这样我们的点分治的答案更新就是 $O(1)$ 的。所以总的复杂度是 $O(n\log n)$ 的。$10^6$ 足矣！

Update 24/2/25：写完 tj 后我跑去写题~~什么先写 tj 后写题的习惯~~，然后过了样例，但是死活是 $\red{\text{WA}}$。然后无意间将哈希的 ```*26``` 换成了 ```*27``` 过了。警钟长鸣。

[*26 WA 记录](https://www.luogu.com.cn/record/148351789)

[*27 AC 记录](https://www.luogu.com.cn/record/148351722)

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 1e6 + 5;

typedef long long ll;
typedef unsigned long long ull;

ll ans;
ll c;
ll n, m;
ll ch[N], S[N];
queue<ll> q;
struct edge{ //都 1e6 了，链式必须整上
	ll to, next;
};
edge e[2 * N]; //记得开两倍！
ll head[N], cnt;
ull ksm[N], _pre[N], _suf[N], hash_pre[N];

ll pre[N], suf[N];

inline void add(int u, int v){ //优雅（？）的加边
	e[++cnt].to = v;
	e[cnt].next = head[u];
	head[u] = cnt;
}

inline void csh(){ //初始化（使用自然溢出哈希）
	ksm[0] = 1;
	for(int i = 1; i <= n; ++i){
		ksm[i] = ksm[i - 1] * 27; //相当于 27 进制下的 1<<i（千万不能是 *26！！！）
	}
	for(int i = 1; i <= n; ++i){
		_pre[i] = _pre[i - 1] * 27 + S[(i - 1) % m + 1]; //hash 前缀
	}
	for(int i = 1, j = m; i <= j; ++i, --j){
		swap(S[i], S[j]); //奇妙的转化方法
	}
	for(int i = 1; i <= n; ++i){
		_suf[i] = _suf[i - 1] * 27 + S[(i - 1) % m + 1]; //hash 后缀
	}
	return ;
}

ll jds[N], mxzs[N], deep[N];
bool vis[N];

void find_zx(int u, int fa){ //找重心，不是找祖先！
	q.push(u);
	jds[u] = 1;
	mxzs[u] = 0;
	for(int i = head[u]; i; i = e[i].next){
		int v = e[i].to;
		if(v == fa || vis[v]) continue;
		find_zx(v, u);
		jds[u] += jds[v];
		mxzs[u] = max(mxzs[u], jds[v]);
	}
	return ;
}

void dfs1(int u, int fa){ //更新答案
	q.push(u);
	deep[u] = deep[fa] + 1; //深度（root 为 0）
	hash_pre[u] = hash_pre[fa] + ch[u] * ksm[deep[u]]; //相当于将 ch[u] 插入到 根到 fa 的路径组成的字符串（倒序） 的前面再求 hash
	if(hash_pre[u] == _pre[deep[u] + 1]){ //距离需要 +1，因为我们将根节点算在 hash_pre 里面了
		int len = m - deep[u] % m;len %= m; //这里其实 m 和 deep[u] 都要 +1，但是都 +1 就相当于不变了
		ans += suf[len];
	}
	if(hash_pre[u] == _suf[deep[u] + 1]){
		int len = m - deep[u] % m;len %= m;
		ans += pre[len];
	}
	for(int i = head[u]; i; i = e[i].next){
		int v = e[i].to;
		if(vis[v] || v == fa) continue;
		dfs1(v, u);
	}
	return ;
}

queue<ll> qu;

void dfs2(int u, int fa){ //更新前后缀数组
	if(hash_pre[u] == _pre[deep[u] + 1]){ //根节点要算，+1
		if(!pre[(deep[u] + 1) % m]) qu.push((deep[u] + 1) % m);
		pre[(deep[u] + 1) % m]++;
	}
	if(hash_pre[u] == _suf[deep[u] + 1]){
		if(!suf[(deep[u] + 1) % m]) qu.push((deep[u] + 1) % m);
		suf[(deep[u] + 1) % m]++;
	}
	for(int i = head[u]; i; i = e[i].next){
		int v = e[i].to;
		if(vis[v] || v == fa) continue;
		dfs2(v, u);
	}
	return ;
}

void dfz(int root){
	find_zx(root, -1);
	int all = jds[root];
	while(!q.empty()){ //使用队列，不然复杂度是错的
		int u = q.front();
		q.pop();
		mxzs[u] = max(mxzs[u], all - jds[u]);
		if(mxzs[u] < mxzs[root]) root = u;
	}
	q.push(root); //重复利用（
	deep[root] = 0;
	hash_pre[root] = ch[root]; //记得将根节点算上！
	if(ch[root] == _pre[1]) pre[1]++; //如果根节点就是前/后缀
	if(ch[root] == _suf[1]) suf[1]++;
	qu.push(1); //队列
	for(int i = head[root]; i; i = e[i].next){
		int v = e[i].to;
		if(vis[v]) continue;
		dfs1(v, root); //先更新答案
		dfs2(v, root); //再更新前后缀信息
	}
	vis[root] = 1;
	while(!q.empty()){ //队列复原
		int u = q.front();
		q.pop();
		deep[u] = 0;
		hash_pre[u] = 0;
	}
	while(!qu.empty()){
		int u = qu.front();
		qu.pop();
		suf[u] = 0, pre[u] = 0;
	}
	for(int i = head[root]; i; i = e[i].next) //继续分治
		if(!vis[e[i].to])
			dfz(e[i].to);

	return ;
}

int read(){ //快读，不用也行
	char ch = getchar();
	int f = 1, x = 0;
	while(ch < '0' || ch > '9'){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(ch >= '0' && ch <= '9'){
		x = x * 10 + int(ch - '0');
		ch = getchar();
	}
	return x * f;
}

int main(){
	c = read();
	while(c--){
		memset(vis, 0, sizeof vis);
		memset(head, 0, sizeof head);
		memset(e, 0, sizeof e);
		ans = 0;
		cnt = 0;
		//多测不清空，爆零泪两行
		n = read(), m = read();
		for(int i = 1; i <= n; ++i){
			char _ch = getchar();
			while(_ch < 'A' || _ch > 'Z') _ch = getchar();
			ch[i] = _ch - 'A';
		}
		//奇妙的读字符串方法
		for(int i = 1; i < n; ++i){
			ll u, v;
			u = read(), v = read();
			add(u, v); //双向加边！
			add(v, u);
		}
		for(int i = 1; i <= m; ++i){
			char _ch = getchar();
			while(_ch < 'A' || _ch > 'Z') _ch = getchar();
			S[i] = _ch - 'A';
		}
		//奇妙的读字符串方法*2
		csh();
		dfz(1);
		printf("%lld\n", ans); //不开 longlong 见祖宗
	}
	return 0;
}
```

~~蒟蒻写题解不易，还请多多支持！~~
