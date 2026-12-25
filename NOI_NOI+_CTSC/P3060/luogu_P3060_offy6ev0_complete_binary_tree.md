**本文章包含：**

- **解题思路**

- **优化**

- **究极~~老六~~卡时**

这题卡了蒟蒻好久。感觉比模式字符串都难。~~**卡了我3天~~

首先，看到这题，我们很容易就想到点分治。那点分治怎么做呢？

我们假设点分治的根为 $rt$。那么如果一个合法的括号序列经过了根节点，那么它就可以分为左半边和右半边。

并且，这题也像模式字符串一样，**$<u,v>$ 和 $<v,u>$ 是不同的**（可以自己推一推，发现组成的括号序列不一样）。

于是，我们就像模式字符串一样，维护括号的前缀和后缀。如果前缀/后缀合法，我们就分别存在桶中。在查询时只要根据前/后缀找对应的后/前缀即可。

但是，出现了很多问题：

1. 什么时候合法？

对于前缀，我们认为 **当左括号有剩余时**，前缀合法。

例如 $(,(()((),((())((),()(()$ 是合法的。而 $),()),)()(())$ 不是合法的。

后缀类似，是 **当右括号有剩余时** 合法。

但是，你肯能会问：$()(()$ 好像是由两组括号拼起来的，这对吗？

对的。因为左边那组括号不会影响答案。

2. 怎么维护最大嵌套括号层数？

定义最大嵌套层数为：**合法** 的前/后缀 **匹配的括号序列** 中最深的嵌套层数。

在这条括号序列的寻找路径上，前缀的最大嵌套层数就是 **曾经栈中右括号最多的个数**。

同理，后缀最大嵌套层数就是 **曾经栈中左括号最多的个数**。

所以，我们在更新的时候要跟一个栈喽？

其实没必要。把左括号当成 $1$，右括号当成 $-1$，此时只需要加减就可以知道栈中的情况了。

---

然后，我们就可以开始更新了。将需要的东西（除了桶）以外全都塞到点分治中作为参数下传。

然后，当合法时，让 ```bowl[多余的括号数] = max(bowl_pre[],最大括号嵌套个数)```（实际上需要两个桶，分别存前/后缀，为了方便演示，我只写了一个桶）。

在寻找答案的时候，直接查找桶中是否存在合法对应前/后缀即可。即 ```ans = max(ans, max(bowl[多余的括号数], 现在的最大括号嵌套个数) + 多余的括号数```，其中 ```bowl[多余的括号数]``` 就相当于另一边的最大括号嵌套个数。注意 **前缀对应后缀，后缀对应前缀**。

一些细节：

- 需要另外开一个桶来判断 ```bowl[多余的括号数]``` 是否被更新过。如果没被更新，那么就不能用它更新答案。

- 记得清空上述的桶！！！

- 判断好根节点归哪边管。

- 最后，~~不要像我一样写错变量名，毕竟这题细节还蛮多的。~~

时间复杂度 $O(n\log n)$

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 40005;

//int mx_pre[N]; //前缀括号最长
//int mx_suf[N]; //后缀括号最长
int bowl_pre[N]; //前缀括号最长
int bowl_suf[N]; //后缀括号最长
bool bool_pre[N];
bool bool_suf[N];
//以上都是匹配的括号

int mxzs[N]; //最大子树
int jds[N]; //root 为根子树大小
char kh[N]; //存括号
bool vis[N];
int ans;
vector<int> e[N];

queue<int> q; //找子树

void find_zx(int u, int fa){
	q.push(u);
	jds[u] = 1, mxzs[u] = 0;
	int L = e[u].size();
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(vis[v] || v == fa) continue;
		find_zx(v, u);
		jds[u] += jds[v], mxzs[u] = max(mxzs[u], jds[v]);
	}
	return ;
}

void find_pre(int u, int fa, int _stack, int mx_pre, int mx_suf){
	//stack 中 ( = +1, ) = -1.
	//前缀括号最长：((((((，也就是 > 0 统计，< 0 更新答案
	//后缀反之
	if(kh[u] == '('){ //前缀括号更新，后缀统计答案
		_stack++;
		mx_pre = max(mx_pre, _stack);
		if(_stack >= 0 && bool_suf[_stack]){
			ans = max(ans, max(mx_suf, bowl_suf[_stack]) + _stack);
		}
	}
	else{
		_stack--;
		mx_suf = max(mx_suf, -_stack);
		if(_stack <= 0 && bool_pre[-_stack]){
			ans = max(ans, max(mx_pre, bowl_pre[-_stack]) - _stack);
		}
	}
	int L = e[u].size();
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(fa == v || vis[v]) continue;
		find_pre(v, u, _stack, mx_pre, mx_suf);
	}
	return ;
}

void find_suf(int u, int fa, int _stack, int mx_pre, int mx_suf){
	//stack 中 ( = +1, ) = -1.
	//前缀括号最长：((((((，也就是 > 0 统计，< 0 更新 bowl
	//后缀反之
	if(kh[u] == '('){
		_stack++;
		mx_pre = max(mx_pre, _stack);
		if(_stack >= 0){
			bool_pre[_stack] = 1;
			bowl_pre[_stack] = max(mx_suf, bowl_pre[_stack]);
		}
	}
	else{
		_stack--;
		mx_suf = max(mx_suf, -_stack);
		if(_stack <= 0){
			bool_suf[-_stack] = 1;
			bowl_suf[-_stack] = max(bowl_suf[-_stack], mx_pre);
		}
	}
	int L = e[u].size();
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(fa == v || vis[v]) continue;
		find_suf(v, u, _stack, mx_pre, mx_suf);
	}
	return ;
}

void dfz(int root){
	find_zx(root, 0);
	int all = jds[root];
	while(!q.empty()){
		int u = q.front();
		q.pop();
		mxzs[u] = max(mxzs[u], all - jds[u]);
		if(mxzs[u] < mxzs[root]) root = u;
	}

	int L = e[root].size();
	for(int i = 0; i < L; ++i){
		int v = e[root][i];
		if(vis[v]) continue;
		if(kh[root] == '(')
			find_pre(v, root, 1, 1, 0);
		else
			find_pre(v, root, -1, 0, 1);
		find_suf(v, root, 0, 0, 0);
	}
	vis[root] = 1;
	memset(bowl_pre, 0, sizeof bowl_pre);
	memset(bowl_suf, 0, sizeof bowl_suf);
	memset(bool_pre, 0, sizeof bool_pre);
	memset(bool_suf, 0, sizeof bool_suf);
	for(int i = 0; i < L; ++i){
		int v = e[root][i];
		if(vis[v]) continue;
		dfz(v);
	}
	return ;
}

int n;

int main(){
//	freopen("std.in", "r", stdin);
//	freopen("ans.out", "w", stdout);
	scanf("%d", &n);
	for(int i = 2; i <= n; ++i){
		int v;
		scanf("%d", &v);
		e[i].push_back(v), e[v].push_back(i);
	}
	for(int i = 1; i <= n; ++i) cin >> kh[i];
	dfz(1);
	printf("%d", ans);
	return 0;
}
```

**如何卡时？**

我们发现，这份代码跑了 $3\text{s}+$，明显很慢。

这很大一部分是 ```memset``` 的锅。

所以，我们把更新 ```bowl``` 的数用队列存储起来，在最后再统一将其赋值为 $0$。这样就得到了很大的优化。

还有，如果子树的大小小于 $2\times ans$，可以不搜，节省时间。

Code：$\text{157ms/6.17MB}$

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 40005;

//int mx_pre[N]; //前缀括号最长
//int mx_suf[N]; //后缀括号最长
int bowl_pre[N]; //前缀括号最长
int bowl_suf[N]; //后缀括号最长
bool bool_pre[N];
bool bool_suf[N];
//以上都是匹配的括号

int mxzs[N]; //最大子树
int jds[N]; //root 为根子树大小
char kh[N]; //存括号
bool vis[N];
queue<int> _pre;
queue<int> _suf;
int ans, n;
vector<int> e[N];

queue<int> q; //找子树

void find_zx(int u, int fa){
	q.push(u);
	jds[u] = 1, mxzs[u] = 0;
	int L = e[u].size();
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(vis[v] || v == fa) continue;
		find_zx(v, u);
		jds[u] += jds[v], mxzs[u] = max(mxzs[u], jds[v]);
	}
	return ;
}

void find_pre(int u, int fa, int _stack, int mx_pre, int mx_suf){
	//stack 中 ( = +1, ) = -1.
	//前缀括号最长：((((((，也就是 > 0 统计，< 0 更新答案
	//后缀反之
	if(kh[u] == '('){ //前缀括号更新，后缀统计答案
		_stack++;
		mx_pre = max(mx_pre, _stack);
		if(_stack >= 0 && bool_suf[_stack]){
			ans = max(ans, max(mx_suf, bowl_suf[_stack]) + _stack);
		}
	}
	else{
		_stack--;
		mx_suf = max(mx_suf, -_stack);
		if(_stack <= 0 && bool_pre[-_stack]){
			ans = max(ans, max(mx_pre, bowl_pre[-_stack]) - _stack);
		}
	}
	int L = e[u].size();
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(fa == v || vis[v]) continue;
		find_pre(v, u, _stack, mx_pre, mx_suf);
	}
	return ;
}

void find_suf(int u, int fa, int _stack, int mx_pre, int mx_suf){
	//stack 中 ( = +1, ) = -1.
	//前缀括号最长：((((((，也就是 > 0 统计，< 0 更新 bowl
	//后缀反之
	if(kh[u] == '('){
		_stack++;
		mx_pre = max(mx_pre, _stack);
		if(_stack >= 0){
			if(!bool_pre[_stack]) _pre.push(_stack);
			bool_pre[_stack] = 1;
			bowl_pre[_stack] = max(mx_suf, bowl_pre[_stack]);
		}
	}
	else{
		_stack--;
		mx_suf = max(mx_suf, -_stack);
		if(_stack <= 0){
			if(!bool_suf[-_stack]) _suf.push(-_stack);
			bool_suf[-_stack] = 1;
			bowl_suf[-_stack] = max(bowl_suf[-_stack], mx_pre);
		}
	}
	int L = e[u].size();
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(fa == v || vis[v]) continue;
		find_suf(v, u, _stack, mx_pre, mx_suf);
	}
	return ;
}

void dfz(int root){
	find_zx(root, 0);
	int all = jds[root];
	while(!q.empty()){
		int u = q.front();
		q.pop();
		mxzs[u] = max(mxzs[u], all - jds[u]);
		if(mxzs[u] < mxzs[root]) root = u;
	}

	int L = e[root].size();
	for(int i = 0; i < L; ++i){
		int v = e[root][i];
		if(vis[v]) continue;
		if(kh[root] == '(')
			find_pre(v, root, 1, 1, 0);
		else
			find_pre(v, root, -1, 0, 1);
		find_suf(v, root, 0, 0, 0);
	}
	vis[root] = 1;
	while(!_pre.empty()){ //队列清空
		int u = _pre.front();
		_pre.pop();
		bowl_pre[u] = bool_pre[u] = 0;
	}
	while(!_suf.empty()){ //队列清空
		int u = _suf.front();
		_suf.pop();
		bowl_suf[u] = bool_suf[u] = 0;
	}
	for(int i = 0; i < L; ++i){
		int v = e[root][i];
		if(jds[v] <= ans * 2) continue; //剪枝
		if(vis[v]) continue;
		dfz(v);
	}
	return ;
}

int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while(ch < '0' || ch > '9'){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(ch >= '0' && ch <= '9'){
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x * f;
}



int main(){
	n = read();
	for(int i = 2; i <= n; ++i){
		int v;
		v = read();
		e[i].push_back(v), e[v].push_back(i);
	}
	for(int i = 1; i <= n; ++i){
		char ch = getchar();
		while(ch != '(' && ch != ')') ch = getchar();
		kh[i] = ch;
		//cin >> kh[i];
	}

	dfz(1);
	printf("%d", ans);
	return 0;
}
```

然后，在一些离谱的剪枝和 [大佬的究极快读](https://blog.csdn.net/qq_36297813/article/details/87874335) ~~这快读竟然不能读字符，我自己加的~~ 下，我成功卡到了 [$\text{131ms}$](https://www.luogu.com.cn/record/148841364)。~~最优解第三好耶~~
