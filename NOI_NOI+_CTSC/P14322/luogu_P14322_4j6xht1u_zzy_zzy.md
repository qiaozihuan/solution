### 前言
考场上胡的做法，赛后补完了，只是理论复杂度高于正解，但常数较小，可以通过。

### 解法
考虑把所有询问离线下来，按右端点扫描线，每新增一个右端点 $r$ 的时候，考虑更新每个左端点的答案。

记 $f_i$ 表示 $i$ 到当前右端点的最大值，$g_i$ 表示 $i$ 到当前右端点的答案，我们分两步来更新 $g$：

1. 对于那些 $f_l\le a_r$ 的左端点 $l$，那么可以被更新的左端点一定是一段区间，所以若 $b_r\equiv x\pmod {\displaystyle a_r}$，则将这段区间的 $g$ 全部加一，顺便更新一下 $f$。
2. 对于 $f_l>a_r$ 的 $l$，这意味着只要 $b_r\equiv x\pmod {\displaystyle f_l}$，那么 $g_l$ 就可以加一，上式可以等价为：

$$f_l\mid \left|b_r-x\right|$$

因此我们可以找到 $\left|b_r-x\right|$ 的所有因数，注意到 $f$ 是有单调性的，因此可以线段树二分出这个连续段的左右端点，对这段区间进行加一操作就行了。

但如果你真就这么写，用线段树维护 $f$，用树状数组维护 $g$，那么复杂度就是 $O(n\sqrt[3] n\log n)$ 的，大概是无法通过的。

观察到区间加的次数有 $n\sqrt[3]n$ 级别次，而只有 $n$ 次查询，因此考虑使用分块进行根号平衡，具体的就是把区间加用差分转成单点改，然后对每个序列块记录一个差分数组的和，查询的时候暴力扫块即可。

但还有一个更大的瓶颈就是 $n$ 次区间覆盖和找 $n\sqrt[3] n$ 次值为 $x$ 的连通块的左右端点，看起来想要根号平衡很难写，但是每次区间覆盖的都是一段完整的值域的块，于是可以考虑值域分块，对于每一个值域块打一个是否存在于 $f$ 中的标记，然后就很 easy 了。

注意一下线段树二分还是要保留，因为你要对于每个 $r$ 找到第一个 $f_l\le a_r$ 的位置。

最终的时间复杂度为 $O((n+q)\sqrt n)$。

### AC code
```cpp
#include<bits/stdc++.h>
#define ls (p<<1)
#define rs (p<<1|1)
using namespace std;
namespace Fastio {
    const int L = 1 << 22;
    inline char gc(){
        static char buf[L],*l = buf,*r = buf;
        if(l == r) r = (l = buf) + fread(buf,1,L,stdin);
        return (l == r) ? EOF : *l++;
    }
    char obuf[L],*p = obuf;
    inline void pc(char c){
        if(p == obuf + L) fwrite(obuf,1,L,stdout),p = obuf;
        *p++ = c;
    }
    inline void flush(){ fwrite(obuf,1,p - obuf,stdout); }
    struct Reader {
        template<typename T> inline Reader& operator >> (T& x){
            x = 0;
            short f = 1; char c = gc();
            while(!isdigit(c)){ if (c == '-') f = -1; c = gc(); }
            while(isdigit(c)) x = 10 * x + (c - '0'),c = gc();
            x *= f;
            return *this;
        }
        Reader(){}
    } cin;
    struct Writer {
        template<typename T> inline Writer& operator << (T x){
            if(x < 0) pc('-'),x = -x;
            static short tp = 0,s[40];
            do s[++tp] = x % 10,x /= 10; while (x);
            while(tp) pc(s[tp--] + '0');
            return *this;
        }
        inline Writer& operator << (const char* s){
            int i = 0;
            while(s[i]) pc(s[i++]);
            return *this;
        }
        inline Writer& operator << (char c){
            pc(c);
            return *this;
        }
        Writer(){}
        ~Writer(){ flush(); }
    } cout;
}
#define cin Fastio::cin
#define cout Fastio::cout
struct node{
	int l,r,id;
}A[1000010];
int a[1000010],b[1000010];
bool cmp(node i,node j){
	return i.r<j.r;
}
int ans[1000010];
int L[1010],R[1010],Sum[1010];
bool Fl[1010];
pair<int,int>qu[1000010];
int ks[1000010],c[1000010];
inline void change(int l,int r){
	int ll=ks[l],rr=ks[r+1];
	c[r+1]--,c[l]++;
	Sum[rr]--,Sum[ll]++;
}
inline int ask(int x){
	int ll=ks[x],sum=0;
	for(int i=1;i<ll;i++)sum+=Sum[i];
	for(int i=L[ll];i<=x;i++)sum+=c[i];
	return sum;
}
int Min[4000010],tag[4000010];
inline void pushdown(int p){
	if(!tag[p])return;
	tag[ls]=tag[rs]=Min[ls]=Min[rs]=tag[p];
	tag[p]=0;
}
inline void Change(int p,int l,int r,int L,int R,int W){
	if(r<L||R<l)return;
	if(l>=L&&r<=R){
		Min[p]=W;
		tag[p]=W;
		return;
	}
	pushdown(p);
	int mid=(l+r)>>1;
	Change(ls,l,mid,L,R,W);
	Change(rs,mid+1,r,L,R,W);
	Min[p]=Min[rs];
}
inline int Ask(int p,int l,int r,int x){
	if(l==r)return Min[p];
	pushdown(p);
	int mid=(l+r)>>1;
	if(x<=mid)return Ask(ls,l,mid,x);
	return Ask(rs,mid+1,r,x);
}
inline int Get(int p,int l,int r,int W){
	if(l==r)return l;
	pushdown(p);
	int mid=(l+r)>>1;
	if(Min[ls]<=W)return Get(ls,l,mid,W);
	return Get(rs,mid+1,r,W);
}
basic_string<int>yin[1000010];
int cntt[1000010];
inline void CC(int x){
	int ll=ks[x];
	for(int i=1;i<ll;i++)Fl[i]=1;
	for(int i=L[ll];i<=x;i++)qu[i].first=qu[i].second=0;
}
inline void CCC(int x,int l,int r){
	int ll=ks[x];
	if(Fl[ll]){
		for(int i=L[ll];i<=R[ll];i++)qu[i].first=qu[i].second=0;
		Fl[ll]=0;
	}
	qu[x]={l,r};
}
bool cun[1000010];

int main(){
	int n,m,x;
	cin>>n>>m>>x;
	int Maxx=0;
	for(int i=1;i<=n;i++)cin>>a[i],Maxx=max(Maxx,a[i]);
	for(int i=1;i<=n;i++)cin>>b[i],cun[abs(b[i]-x)]=1;
	for(int i=1;i<=m;i++)cin>>A[i].l;
	for(int i=1;i<=m;i++)cin>>A[i].r,A[i].id=i;
	for(int i=1;i<=1e6;i++){
		for(int j=i;j<=1e6;j+=i)cntt[j]++;
	}
	for(int i=1;i<=1e6;i++){
		if(cun[i])yin[i].reserve(cntt[i]);
	}
	for(int i=1;i<=1e6;i++){
		for(int j=i;j<=1e6;j+=i){
			if(cun[j])yin[j].push_back(i);
		}
	}
	sort(A+1,A+m+1,cmp);
	int len=sqrt(max(n,Maxx)),tot=0;
	for(int i=1;i<=max(n,Maxx);i++){
		ks[i]=(i-1)/len+1;
		if((i-1)%len==0){
			L[++tot]=i;
			Fl[tot]=1;
		}
		if(i%len==0){
			R[tot]=i;
		}
	}
	R[tot]=n;
	int now=1;
	for(int i=1;i<=n;i++){
		int pos=Get(1,1,n,a[i]);
		if(x%a[i]==b[i]%a[i]){
			change(pos,i);
		}
		Change(1,1,n,pos,i,a[i]);
		CC(a[i]-1),CCC(a[i],pos,i);
		if(b[i]==x){
			change(1,pos-1);
		}
		else{
			int zhi=abs(b[i]-x);
			for(int y:yin[zhi]){
				if(Fl[ks[y]])continue;
				int pos1=qu[y].first;
				if(pos1>pos-1||!pos1)continue;
				int pos2=qu[y].second;
				pos2=min(pos2,pos-1);
				change(pos1,pos2);
			}
		}
		while(now<=m&&A[now].r<=i){
			ans[A[now].id]=ask(A[now].l);
			now++;
		}
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<" ";
	return 0;
}
```
