首先我们考虑先弱化一下问题，对于每次询问，你现在有若干个 $1$ 点，求答案，然后好像就是 [P4606 [SDOI2018] 战略游戏](https://www.luogu.com.cn/problem/P4606) 这道题了。维护这个东西用圆方树很简单，只需要维护一个路径并即可，很容易想到虚树，然后计算点与虚树中它的最近祖先的答案加在一起就行了。如果你不会虚树，我们可以考虑合并一下答案，发现我们只需要先丢掉虚树的根，然后把每个点的贡献算在它到祖先的边上，然后维护这个路径并是很容易的，按照 dfs 序相邻的计算一次路径答案即可，然后记得除以 $2$，最后在加上虚树根的贡献，答案就是 $n$ 减去你算出来的这个值。回到此题，你的时间肯定会爆，考虑优化，注意到每次只会变动一个点，那很容易维护了，刚刚不是要维护点之间的 dfs 序顺序吗，这个东西用 set 很容易维护，然后变化的贡献也就只有相邻的贡献，加加减减一下就好了，具体看代码，实现没什么细节。

~~不是，我怎么是最优解啊。~~

**Code:**

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define il inline
#define re register
#define pii pair<int,int>
#define fs first
#define sc second
using namespace std;
struct IO {
    static const int inSZ = 1 << 17;
    char inBuf[inSZ], *in1, *in2;
    template<class T> inline __attribute((always_inline))
    T read() {
        if (in1 > inBuf + inSZ - 32) [[unlikely]] {
            auto len = in2 - in1;
            memcpy(inBuf, in1, len);
            in1 = inBuf, in2 = inBuf + len;
            in2 += fread(in2, 1, inSZ - len, stdin);
            if (in2 != inBuf + inSZ) *in2 = 0;
        }
        T res = 0;
        unsigned char c;
        bool neg = 0;
        while ((c = *in1++) < 48) neg = c == 45;
        while (res = res * 10 + (c - 48), (c = *in1++) >= 48);
        return neg ? -res : res;
    }
    static const int outSZ = 1 << 21;
    char outBuf[outSZ], *out;
    template<class T> inline __attribute((always_inline))
    void write(T x) {
        if (out > outBuf + outSZ - 32) [[unlikely]]
        {
            fwrite(outBuf, 1, out - outBuf, stdout), out = outBuf;
		}
        if (!x) return *out++ = 48, void();
        if (x < 0) *out++ = 45, x = -x;
        alignas(2) const char* digits =
        "0001020304050607080910111213141516171819"
        "2021222324252627282930313233343536373839"
        "4041424344454647484950515253545556575859"
        "6061626364656667686970717273747576777879"
        "8081828384858687888990919293949596979899";
        alignas(64) static char buf[20];
        char* p = buf + 20;
        while (x >= 10) memcpy(p -= 2, digits + x % 100 * 2, 2), x /= 100;
        if (x) *--p = 48 + x;
        auto len = buf + 20 - p;
        memcpy(out, p, len), out += len;
    }
    void init() {
        in1 = in2 = inBuf + inSZ;
        out = outBuf;
    }
    ~IO() { fwrite(outBuf, 1, out - outBuf, stdout); }
} IO;
template<class T = int> inline T read() {
    return IO.read<T>();
}
template<class T> inline void print(T x, char c) {
    IO.write(x), *IO.out++ = c;
}
template<class T> inline void print(T x) {
    IO.write(x);
}
inline __attribute((always_inline)) void printCh(char c) {
    *IO.out++ = c;
}
const int N=1e6+6;
struct edge{
	int v,next;
};
edge e[N<<1],eg[N<<1];
int t,n,n_,m,Q,k,head[N],head_[N],low[N],dfn[N],q[N],cnt,tp,top[N],sz[N],son[N],f[N],sum[N],dep[N],lc,st[N];
struct qwq_{
	int z;
	friend bool operator < (qwq_ x,qwq_ y)
	{
		return dfn[x.z]<dfn[y.z];
	}
};
set<qwq_> a;
il void add(re edge* e,re int* head,re int u,re int v){e[++k]={v,head[u]},head[u]=k;return;}
il void tarjan(re int u)
{
	low[u]=dfn[u]=++cnt,q[++tp]=u;
	for(re int i=head_[u];i;i=eg[i].next){
		re int v=eg[i].v;
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
			if(low[v]>=dfn[u]){n++;add(e,head,u,n),add(e,head,n,u);
				while(q[tp+1]^v)
					add(e,head,q[tp],n),add(e,head,n,q[tp]),tp--;
			}
		}
		else low[u]=min(low[u],dfn[v]);
	}
	return;
}
il void dfs(re int u,re int fa_)
{
	f[u]=fa_,sz[u]=1,dep[u]=dep[fa_]+1;
	for(re int i=head[u],v;i;i=e[i].next)
		if((v=e[i].v)^fa_)
			dfs(v,u),sz[u]+=sz[v],(sz[v]>sz[son[u]]?son[u]=v,0:0);
	return;
}
il void dfs(re int u)
{
	dfn[u]=++cnt,sum[cnt]+=(u<=n_);
	if(son[u])top[son[u]]=top[u],sum[cnt+1]=sum[cnt],dfs(son[u]);
	for(re int i=head[u],v;i;i=e[i].next)
		if(((v=e[i].v)^f[u])&&(v^son[u]))
			top[v]=v,sum[cnt+1]=0,dfs(v);
	return;
}
il int lca(re int x,re int y)
{
	re int awa=0;
	while(top[x]^top[y]){
		if(dep[top[x]]<dep[top[y]])
			swap(x,y);
		awa+=sum[dfn[x]],x=f[top[x]];
	}
	if(dep[x]>dep[y])
		swap(x,y);lc=x;
	awa+=sum[dfn[y]]-sum[dfn[x]];
	return awa;
}
signed main()
{
	IO.init();
	n_=n=read();
	m=read();
	Q=read();
	for(re int i=1;i<=m;i++){
		re int u,v;
		u=read();
		v=read();
		add(eg,head_,u,v);
		add(eg,head_,v,u);
	}k=0;
	tarjan(1);
	dfs(1,0);
	cnt=0;
	dfs(1);
	re int ln=0,awa=0;
	for(;Q;Q--){
		re int x=read();
		if(st[x]){
			qwq_ x_;x_.z=x;
			auto it=a.find(x_);
			set<qwq_>::iterator nt,lt;
			if(it!=a.begin())lt=next(it,-1);
			else lt=prev(a.end());
			if(next(it,1)!=a.end())nt=next(it,1);
			else nt=a.begin();
			awa-=lca(it->z,lt->z);
			awa-=lca(it->z,nt->z);
			awa+=lca(lt->z,nt->z);
			a.erase(it);
			ln--;
		}
		else{
			qwq_ x_;x_.z=x;
			a.insert(x_);
			auto it=a.find(x_);
			set<qwq_>::iterator nt,lt;
			if(it!=a.begin())lt=next(it,-1);
			else lt=prev(a.end());
			if(next(it,1)!=a.end())nt=next(it,1);
			else nt=a.begin();
			awa+=lca(it->z,lt->z);
			awa+=lca(it->z,nt->z);
			awa-=lca(lt->z,nt->z);
			ln++;
		}
		re int qwq=awa/2;
		if(!a.empty())
			lca(a.begin()->z,a.rbegin()->z),qwq+=(lc<=n_);
		st[x]^=1;
		print(n_-qwq,'\n');
	}
	return 0;
}
```
