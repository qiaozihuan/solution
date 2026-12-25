有一个题解让我在做这题之前先看看星战。

大彻大悟。

---

不难发现我们如果真的对于每一个询问都找出每一个模式串的出现次数，那么最好也是 $\mathrm{O}(nq)$ 的。

~~然后 Hootime 就不会做了~~

观察星战可知，我们有一种名叫和哈希的东西。

那么我们可以对于每一个竞争关系都赋一个权，钦定其中一方为正而另一方为负。如果两个模式串出现次数相等，那么出现次数乘以权的和必定为 $0$。那么我们把权挂在 ACAM 上然后直接对于文本串匹配即可。

复杂度线性乘以字符集大小。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 1000006
using namespace std;

#define bs (1<<20)
char buf[bs], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,bs,stdin),p1==p2)?EOF:*p1++)
template<typename T>
inline void read(T& x){
	x = 0; int w = 1;
	char ch = gc();
	while(ch < '0' || ch > '9'){
		if(ch == '-') w = -w;
		ch = gc();
	}
	while(ch >= '0' && ch <= '9')
		x = (x<<3)+(x<<1)+(ch^48), ch = gc();
	x *= w;
}
inline void read(char* a){
	*++a = gc();
	while(*a == '\r' || *a == '\n') *a = gc();
	while(*a != '\r' && *a != '\n' && *a != EOF) *++a = gc();
	*a = 0;
	return;
}
template<typename T, typename ...Args>
inline void read(T& x, Args& ...y){
	return read(x), read(y...);
}

mt19937 rnd(random_device{}());
char a[N];
int son[N][32], fail[N], idx[N], iidx[N], tsiz = 1; llong tag[N];
int n, m, q;

#define ctoi(x) (x==32?27:(x^96))
int que[N], he, ta;

int main(){
	freopen("in.txt", "r", stdin);
	read(n, m, q);
	for(int i = 1, l; i <= n; ++i){
		read(a), l = strlen(a+1);
		int x = 1;
		for(int i = 1; i <= l; ++i){
			if(!son[x][ctoi(a[i])]) son[x][ctoi(a[i])] = ++tsiz;
			x = son[x][ctoi(a[i])];
		}
		idx[x] = i, iidx[i] = x;
	}
	for(int i = 1; i <= m; ++i){
		int u, v; read(u, v);
		llong val = rnd();
		tag[iidx[u]] += val, tag[iidx[v]] += -val;
	}
	he = 1, ta = 0;
	for(int i = 1; i <= 27; ++i){
		if(son[1][i]) fail[son[1][i]] = 1, que[++ta] = son[1][i];
		else son[1][i] = 1;
	}
	while(he <= ta){
		int x = que[he++];
		tag[x] += tag[fail[x]];
		for(int i = 1; i <= 27; ++i){
			if(son[x][i]) fail[son[x][i]] = son[fail[x]][i], que[++ta] = son[x][i];
			else son[x][i] = son[fail[x]][i];
		}
	}
	while(q--){
		read(a); int l = strlen(a+1);
		int x = 1; llong res = 0;
		for(int i = 1; i <= l; ++i){
			x = son[x][ctoi(a[i])];
			res += tag[x];
		}
		puts(res ? "no" : "yes");
	}
	return 0;
}

```
