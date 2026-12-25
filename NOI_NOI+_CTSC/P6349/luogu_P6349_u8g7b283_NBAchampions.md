我感觉这题还是可以的。

这里先讲一个东西，就是如何判断两个区间相交。

我们假设一个平面，把第一个区间 $[l,r]$ 映射到 $(l,r)$ 这个点上。

接下来我们把另一个区间 $[L,R]$ 映射到点 $[R,L]$ 上。

那么我们可以发现，$[l,r]$ 与 $[L,R]$ 相交当且仅当 $(R,L)$ 在 $(l,r)$ 的左上或右下方向。

所以我们先把所有的 $m$ 个询问放到平面上。

接下来我们考虑暴力怎么做，是不是枚举 $1\sim n$，设一个变量 $s$，如果当前区间和询问区间相交就 $s+1$，否则 $s=0$。然后答案就是过程中 $s$ 的最大值。

显然这个修改是可以直接丢到 kd-tree 上的。

然后对于过程中的最大值，直接把 [CPU监控](https://www.luogu.com.cn/problem/P4314) 的做法丢过来就行了，这个东西还是比较简单的。

然后这个题就做完了，比较卡常数。

```cpp
/*
Cute Utena
*/
#include<bits/stdc++.h>
using namespace std;
#define SZ 1 << 20
char buf[SZ], *pa(buf), *pb(buf), pbuf[SZ], *pp(pbuf);
#define getchar() (pa == pb && (pb = buf + fread(pa = buf, 1, SZ, stdin)) == buf ? EOF : *pa++)
#define putchar(c) (pp - pbuf == SZ && fwrite(pp = pbuf, 1, SZ, stdout), *pp++ = (c))
struct IOS { IOS() { cin.tie(nullptr) -> sync_with_stdio(false); }} IOS;
struct Flush { ~Flush() { fwrite(pbuf, 1, pp - pbuf, stdout); }} Flush;
inline void read(char &c) { while (!isgraph(c = getchar())); }
inline void read(char *s) { char c; for (read(c); isgraph(c); c = getchar()) *s++ = c; *s = '\0'; }
inline void read(string &s) { s = ""; char c; for (read(c); isgraph(c); c = getchar()) s += c; }
template<class T> inline void read(T &x) { bool f = x = 0; char c; while (!isdigit(c = getchar())) f ^= c == 45; while (isdigit(c)) x = x * 10 + (c & 15), c = getchar(); f && (x = -x); }
inline void write(char c) { putchar(c); }
inline void write(char *s) { while (*s) putchar(*s++); }
inline void write(const char *s) { while (*s) putchar(*s++); }
inline void write(string s) { for (char c : s) putchar(c); }
template<class T> inline void write(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) write(x / 10); putchar(x % 10 ^ 48); }
#define pii pair<int, int>
#define fi first
#define se second
template<class T, class t> inline void write(pair<T, t> p) { write('('), write(p.fi), write(", "), write(p.se), write(')'); }
template<class T> inline T read() { T x; return read(x), x; }
template<class T, class... t> inline void read(T &&x, t&&... y) { read(x), read(y...); }
template<class T, class... t> inline void write(T x, t... y) { write(x), write(y...); }
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define N 200010
int n,m,q,b[N],cnt,rt,l[N],r[N],ans[N],le[N],ri[N];
struct stu{
    int l[2],r[2],p[2],ls,rs,v,hv,tag,htag,maxn,hmax,cov,hcov,vis;
    __inline__ void _cov(int k,int hk){
        if(vis){hcov=max(hcov,hk);}
        else{vis=1;hcov=hk;}
        hmax=max(hmax,hk);
        hv=max(hv,hk);
        v=maxn=cov=k;tag=0;
    }
    __inline__ void _add(int k,int hk){
        htag=max(htag,tag+hk);
        hmax=max(hmax,maxn+hk);
        hv=max(hv,v+hk);
        v+=k;tag+=k;maxn+=k;
    }
    __inline__ void _chg(int k,int hk){
        if(vis){_cov(cov+k,cov+hk);}
        else{_add(k,hk);}
    }
}t[N];
__inline__ void pushup(int p){
    t[p].l[0]=t[p].r[0]=t[p].p[0];
    t[p].l[1]=t[p].r[1]=t[p].p[1];
    t[p].maxn=t[p].v;t[p].hmax=t[p].hv;
    if(t[p].ls){
        t[p].maxn=max(t[p].maxn,t[t[p].ls].maxn);
        t[p].hmax=max(t[p].hmax,t[t[p].ls].hmax);
        t[p].l[0]=min(t[p].l[0],t[t[p].ls].l[0]);t[p].r[0]=max(t[p].r[0],t[t[p].ls].r[0]);
        t[p].l[1]=min(t[p].l[1],t[t[p].ls].l[1]);t[p].r[1]=max(t[p].r[1],t[t[p].ls].r[1]);
    }
    if(t[p].rs){
        t[p].maxn=max(t[p].maxn,t[t[p].rs].maxn);
        t[p].hmax=max(t[p].hmax,t[t[p].rs].hmax);
        t[p].l[0]=min(t[p].l[0],t[t[p].rs].l[0]);t[p].r[0]=max(t[p].r[0],t[t[p].rs].r[0]);
        t[p].l[1]=min(t[p].l[1],t[t[p].rs].l[1]);t[p].r[1]=max(t[p].r[1],t[t[p].rs].r[1]);
    }
}
__inline__ void pushdown(int p){
    if(t[p].ls){t[t[p].ls]._chg(t[p].tag,t[p].htag);}
    if(t[p].rs){t[t[p].rs]._chg(t[p].tag,t[p].htag);}
    t[p].tag=t[p].htag=0;
    if(t[p].vis){
        if(t[p].ls){t[t[p].ls]._cov(t[p].cov,t[p].hcov);}
        if(t[p].rs){t[t[p].rs]._cov(t[p].cov,t[p].hcov);}
        t[p].cov=t[p].hcov=t[p].vis=0;
    }
}
__inline__ void append(int &p){
    if(!p){return;}
    pushdown(p);
    b[++cnt]=p;
    append(t[p].ls);
    append(t[p].rs);
    p=0;
}
__inline__ void calc(int p){
    if(!p){return;}
    pushdown(p);
    if(t[p].ls){calc(t[p].ls);}
    if(t[p].rs){calc(t[p].rs);}
}
__inline__ int build(int l,int r,int col=0){
    int mid=(l+r)>>1;
    nth_element(b+l,b+mid,b+r+1,[col](int x,int y){return t[x].p[col]<t[y].p[col];});
    int p=b[mid];
    if(l<mid){t[p].ls=build(l,mid-1,col^1);}
    if(r>mid){t[p].rs=build(mid+1,r,col^1);}
    pushup(p);
    return p;
}
__inline__ void update(int p,int l[2],int r[2],int k){
    if(l[0]>t[p].r[0]||r[0]<t[p].l[0]||l[1]>t[p].r[1]||r[1]<t[p].l[1]){return;}
    if(l[0]<=t[p].l[0]&&t[p].r[0]<=r[0]&&l[1]<=t[p].l[1]&&t[p].r[1]<=r[1]){t[p]._chg(k,k);return;}
    pushdown(p);
    if(l[0]<=t[p].p[0]&&t[p].p[0]<=r[0]&&l[1]<=t[p].p[1]&&t[p].p[1]<=r[1]){t[p].hv=max(t[p].hv,t[p].v+k);t[p].v+=k;}
    if(t[p].ls){update(t[p].ls,l,r,k);}if(t[p].rs){update(t[p].rs,l,r,k);}
    pushup(p);
}
__inline__ void _update(int p,int l[2],int r[2],int k){
    if(l[0]>t[p].r[0]||r[0]<t[p].l[0]||l[1]>t[p].r[1]||r[1]<t[p].l[1]){return;}
    if(l[0]<=t[p].l[0]&&t[p].r[0]<=r[0]&&l[1]<=t[p].l[1]&&t[p].r[1]<=r[1]){t[p]._cov(k,k);return;}
    pushdown(p);
    if(l[0]<=t[p].p[0]&&t[p].p[0]<=r[0]&&l[1]<=t[p].p[1]&&t[p].p[1]<=r[1]){t[p].hv=max(t[p].hv,k);t[p].v=k;}
    if(t[p].ls){_update(t[p].ls,l,r,k);}if(t[p].rs){_update(t[p].rs,l,r,k);}
    pushup(p);
}
__inline__ int ask(int p,int l[2],int r[2]){
    if(l[0]>t[p].r[0]||r[0]<t[p].l[0]||l[1]>t[p].r[1]||r[1]<t[p].l[1]){return 0;}
    if(l[0]<=t[p].l[0]&&t[p].r[0]<=r[0]&&l[1]<=t[p].l[1]&&t[p].r[1]<=r[1]){return t[p].hmax;}
    int maxn=0;pushdown(p);
    if(l[0]<=t[p].p[0]&&t[p].p[0]<=r[0]&&l[1]<=t[p].p[1]&&t[p].p[1]<=r[1]){maxn=t[p].hv;}
    if(t[p].ls){maxn=max(maxn,ask(t[p].ls,l,r));}if(t[p].rs){maxn=max(maxn,ask(t[p].rs,l,r));}
    pushup(p);
    return maxn;
}
signed main(){
    read(m,q);rep(i,1,m){read(l[i],r[i]);}
    rep(i,1,q){
        read(le[i],ri[i]);
        int tmp[2]={le[i],ri[i]};
        n++;
        t[n].p[0]=t[n].l[0]=t[n].r[0]=tmp[0];t[n].p[1]=t[n].l[1]=t[n].r[1]=tmp[1];
        t[n].ls=t[n].rs=t[n].v=t[n].hv=t[n].tag=t[n].htag=t[n].maxn=t[n].hmax=t[n].cov=t[n].hcov=t[n].vis=0;
		b[i]=i;
    }
	rt=build(1,n);
    rep(i,1,m){
		int L[2],R[2];
		L[0]=R[0]=r[i];L[1]=R[1]=l[i];
		update(rt,L,R,-1);
		L[0]=0;R[0]=r[i];L[1]=l[i];R[1]=1e9+1;
		update(rt,L,R,1);
		L[0]=r[i];R[0]=1e9+1;L[1]=0;R[1]=l[i];
		update(rt,L,R,1);
		L[0]=0;R[0]=r[i]-1;L[1]=0;R[1]=l[i]-1;
		_update(rt,L,R,0);
		L[0]=r[i]+1;R[0]=1e9+1;L[1]=l[i]+1,R[1]=1e9+1;
		_update(rt,L,R,0);
    }
	calc(rt);
    rep(i,1,q){
        write(t[i].hv,'\n');
    }
    return 0;
}
```
