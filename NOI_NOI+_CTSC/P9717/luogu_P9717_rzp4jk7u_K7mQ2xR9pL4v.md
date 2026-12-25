每次只 $01$ 变成 $10$，所以当不存在 $0$ 连续段时，会形成循环的情况，循环节长度就是最小整周期，kmp 求一下。

如果 $cnt_0>cnt_1$，每个字符反转之后整串翻转，可以证明原串 $01$ 操作时和现在的串是同方位。

现在的问题是如何计算最小的轮数使得正好不生成 $0$ 连续段。

先断环成链，定义 $x_{i}(t)$ 表示 $t$ 轮后，第 $i$ 个 $0$ 在哪个位置。发现这个位置在 $t+1$ 轮会不会 $+1$，只关于 $x_{i+1}(t)$ 是不是紧挨在它后面，所以转移是 $x_{i}(t+1)=\min\{x_{i+1}(t)-1,x_i(t)+1\}$。

展开 $t$ 之后就发现 $x_i(t)=\min_{j=0}^t x_{i+j}(0)-j+t-j$。

直接二分之后单调队列维护这个 $x_i(t)$ 可以做到 $O(n \log n)$，但是还不足以通过。

考虑满足答案的条件，就是 $x_{i+1}(t)-x_i(t)\geq 2$，我们展开并化简一下，$\min_{j=1}^{t+1} (x_{i+j}(0)-2j)-\min_{j=0}^t (x_{i+j}(0)-2j)\geq 0$。

只会在 $j=t+1$ 这位上产生差异，所以只要保证 $x_{i+t+1}(0)-2(t+1) \geq \min_{j=0}^t (x_{i+j}(0)-2j)$。

如果定义 $g_i=x_{i}(0)-2i$，也就是相当于 $g_{i+t+1}+2i\geq \min_{j=0}^t g_j+2i$，现在变成只要维护最近的 $g_j \leq g_i$ 的位置 $pos_i = j$，那么 $j$ 之前的位置都满足条件，于是 $t=\max_i (i-pos_i+1)$。

具体就是用单调栈求出来答案之后，在 $[cnt_0+1,2cnt_0]$ 上计算答案。

总复杂度 $O(n)$。

```cpp
const int N = 1e7 + 19;
char s[N],c[N];
int f[N],Q[N],H,T,stk[N],top,n,v[N],nxt[N];
void solve() {
	scanf("%s",s+1);
	n=strlen(s+1);
	int k=0;
	for (int i=1;i<=n;++i) k+=s[i]=='0';
	if (2*k>n) {
		for (int i=1;i<=n;++i) s[i]^=1;
		for (int i=1;i<=n/2;++i) swap(s[i],s[n-i+1]);
		k=n-k;
	}int len=0;
	for (int i=1;i<=n;++i) if (s[i]=='0') f[++len]=i;
	for (int i=1;i<=n;++i) if (s[i]=='0') f[++len]=i+n;
	int t=0;
	stk[++top]=0; v[0]=-1e9;
	for (int i=1;i<=len;++i) {
		v[i]=f[i]-2*i;
		while (top&&v[stk[top]]>v[i]) --top;
		if (i>len/2) t=max(t,i-stk[top]-1);
		stk[++top]=i;
	}
	for (int i=1;i<=n;++i) c[i]='1';
	H=1,T=0;
	for (int i=len;i;--i) {
		while (H<=T&&Q[H]-i>t) ++H;
		while (H<=T&&v[Q[T]]>=v[i]) --T;
		Q[++T]=i;
		if (i<=len/2) {
			int to=v[Q[H]]+t+2*i;
			c[(to-1)%n+1]='0';
		}
	}
	int d=n;
	for (int i=2,j=0;i<=n;++i) {
		while (j&&c[i]!=c[j+1]) j=nxt[j];
		j+=c[i]==c[j+1];
		nxt[i]=j;
	}
	if (n%(n-nxt[n])==0) d=n-nxt[n];
	write(t+d);
}
signed main() {
	int t=read();
	while (t--) solve();
	return 0;
}
```
