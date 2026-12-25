本文提供不同的实现方式。非常方便，不需要分类讨论。

### Part 0 结论部分（可跳过，其他题解均有介绍）

定义其中的 $\text{popc}(x+y)$ 运算为 $x*y$，写出表格：

|$*$|$0$|$1$|$2$|
|:-:|:-:|:-:|:-:|
|$0$|$0$|$1$|$1$|
|$1$|$1$|$1$|$2$|
|$2$|$1$|$2$|$1$|

发现 $1,2$ 之间的运算相当于异或。

----

先特判序列全 $0$，答案为 $0$，然后考虑在什么情况下答案会为 $2$（定义这种情况**不合法**）。先观察一些简单的情况，比如：

+ 序列没有 $0$ 且 $2$ 有奇数个；
+ 序列为 $202$。

进一步，观察序列只剩一个 $0$ 的情况。

+ 若 $0$ 的两边可能出现 $1$ 或 $2$，那么必有一种能规约到**没有 $0$ 且 $2$ 有偶数个**的情况，合法；
+ 若 $0$ 的两边只能出现 $1$，显然整个序列都没有 $2$，那么显然合法。
+ 否则，$0$ 的两边只能出现 $2$，这种情况和 $202$ 类似，不合法。显然这种情况一定是 $1\dots12021\dots1$。

在多个 $0$ 的情况下一定合法，在此略去证明。

~~赛时果断打表，避免了一系列观察。~~

### Part 1 实现方式

我们的大致操作是，枚举一个位置，快速判断其删除后是否仍合法，然后将其删去。显然每次只可能删除开头的几个位置。因此如果能 $\mathcal{O}(1)$ 删除和判断就能解决该问题。

如何快速判断一个序列是否形如 $1\dots12021\dots1$？

首先我们要考虑用什么数据结构维护序列。每次删除一个数，剩余的拼接在一起，貌似**链表**是最简单的选择。

然而链表不支持访问任意位置，但是它支持**考察邻域**。我们用考察邻域的方式重写判定：

+ $0$ 的数量为 $1$，$2$ 的数量为 $2$，剩余均为 $1$；
+ 序列中存在一个子串 $20$，一个子串 $02$。

这样在执行链表删除操作的时候很容易顺便维护（加边、断边的时候维护 $20$ 和 $02$ 的数量）。

### Part 2 代码实现

```cpp
const ull base = 13331;
struct Data{
	int c[2], c20, c02;
	Data(int a=0,int b=0,int q=0,int d=0){ c[0]=a, c[1]=b, c20=q, c02=d; }
	bool check(){
		if(!c[0]) return !(c[1]&1);
		else if(c[0]==1 && c[1]==2 && c20==1 && c02==1) return 0;
		return 1;
	} // 判定
}glo, cpy;
// 一个结构体维护链表信息
int n;
ull hsh;
inline void push(int x){
	hsh = hsh * base + x;
} // 更新操作序列
char s[100005];
int nx[100005], pr[100005], a[100005];

int pp[5] = {0, 1, 1, 2, 1};
inline int calc(int x,int y){
	return pp[x+y];
}
inline void sle(int x, int d){
	if(x^1) cpy.c[!!x] += d;
}// 加点、删点
inline void slo(int x,int y,int d){
	if(a[x]==0 && a[y]==2) cpy.c02 += d;
	if(a[x]==2 && a[y]==0) cpy.c20 += d;
}// 加边、断边
inline void modify(int x){
	cpy = glo; int y = nx[x];
	if(pr[x]) slo(pr[x], x, -1);
	slo(x, y, -1);
	if(nx[y]) slo(y, nx[y], -1);
	sle(a[x], -1); sle(a[y], -1);
	
	sle(calc(a[x],a[y]), 1);
	int tmp=a[x]; a[x]=calc(a[x], a[y]);
	if(pr[x]) slo(pr[x], x, 1); 
	if(nx[y]) slo(x, nx[y], 1);
	a[x] = tmp;
}
void procedure(){
	hsh=0; bool flg=1; glo=Data();
	scanf("%s", s);
	n=strlen(s);
	for(int i=1;i<=n;i++) a[i]=s[i-1]-'0';
	for(int i=1;i<=n;i++) flg&=(a[i]==0);
	if(flg){
		for(int i=1;i<n;i++) push(1);
		printf("%d %llu\n", 0, hsh);
		return;
	}
	for(int i=1;i<=n;i++)
		pr[i]=nx[i]=0;
	for(int i=1;i<=n;i++){
		if(a[i]^1) glo.c[!!a[i]]++;
		if(i<n){
			nx[i]=i+1; pr[i+1]=i;
			if(a[i]==2 && a[i+1]==0) glo.c20++;
			if(a[i]==0 && a[i+1]==2) glo.c02++;
		}
	}
	if(!glo.check()){
		for(int i=1;i<n;i++) push(1);
		printf("%d %llu\n", 2, hsh);
		return;
	}
	for(int T=1;T<n;T++){
		int hd=1, cnt=1;
		while(1){
			modify(hd);
			if(cpy.check()){
				glo=cpy;
				a[hd] = calc(a[hd], a[nx[hd]]);
				pr[nx[nx[hd]]] = hd;
				nx[hd] = nx[nx[hd]];
				push(cnt);
				break;
			}
			hd=nx[hd]; cnt++;
			if(!hd) break;
		} // 找到最靠前的合法位置并删除
	}
	printf("%d %llu\n", 1, hsh);
}
```
