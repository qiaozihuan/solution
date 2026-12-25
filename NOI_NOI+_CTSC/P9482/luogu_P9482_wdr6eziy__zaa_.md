串串题！

很好吧，我们看到要比较字符串字典序大小时，我们可以想到用后缀数组，然后由于题目里面有关于反串的要求，所以说我们正反字符串连在一起就可以得出每个子串的字典序顺序。

我们现在想要 $s[i:i+l−1]<R(s[i+l:i+2l−1])$ 比较的时候我们就可以用后缀数组算出来的东西了，然后由于有限制 $1\le l \le r$，那么这就是一个非常显然的二维数点，然后由于 $1\le l \le r$ 不好枚举，所以我们直接从大到小枚举字典序，然后每次加入一个数（由于我们要两边长度相等，所以我们要按照奇偶性分成两个树状数组维护），那么对于一个左端点他合法的右端点一定被加入过，所以我们考虑哪些不合法的被加入过，就只有相等的可能，否则就会在相等之前被匹配出来，如果大了就是合法的，小了加不进去。所以我们要减去他们。

然后我们可以考虑用 manacher 算法，把所有偶回文串的贡献删去。回文串有一个性质就是如果 $S[l,r]$ 是回文串（$r-l+1\ge 3$），那么 $S[l+1,r-1]$ 也一定是回文串。那么我们就可以对于每个回文中心 $[x,x+1]$（因为要偶回文串），假设它最长回文串长度为 $len$，那么 $[x-len+1,len]$ 都有这一个合法的回文中心。然后再用一个树状数组，我们从左到右扫一遍，对于每个回文中心的最小合法左端点，我们都可以加入回文中心（假设是靠左的那一个）到树状数组中，然后对于每个限制条件 $[i,r]$，多算的就是 $[i,i+r-1]$ 中加入的回文中心的个数。

时间复杂度：$O(n\log n)$。

我的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=1e6+5,Mod=998244353;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
//typedef __int128_t i128;
//i128 _base=1;
//inline int mol(int x){return x-Mod*(_base*x>>64);}
//inline void Add(int &x,int y){x=mol(x+y+Mod);}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
int n,m,q;
int t[N];
int rak[N],sa[N],tag[N],tp[N];
inline void GetSA(int len){
	m=50000;
For(i,1,len) rak[i]=t[i];
	For(i,1,m) tag[i]=0; 
	For(i,1,len) tag[rak[i]]++;
	For(i,1,m) tag[i]+=tag[i-1];
	Rof(i,len,1) sa[tag[rak[i]]--]=i;
	for(int k=1;k<=len;k<<=1){
		int p=0;
		For(i,0,m) tag[i]=0;
		For(i,len-k+1,len) tp[++p]=i;
		For(i,1,len) if(sa[i]>k) tp[++p]=sa[i]-k;
		For(i,1,len) tag[rak[i]]++;
		For(i,1,m) tag[i]+=tag[i-1];
		Rof(i,len,1) sa[tag[rak[tp[i]]]--]=tp[i],tp[i]=0;
		swap(rak,tp);
		rak[sa[1]]=1;
		p=1;
		For(i,2,len){
			rak[sa[i]]=(tp[sa[i]]==tp[sa[i-1]]&&tp[sa[i]+k]==tp[sa[i-1]+k])?p:++p;
		}
		m=p;
	}
}
int p[N];
char s[N];
void manacher(){
	t[0]='@';
	int q=0;
	t[++q]='#';
	for(int i=1;i<=n;++i){
		t[++q]=s[i];
		t[++q]='#';
	}
	t[q+1]='%';
	int mx=0,mid=0;
	For(i,1,q) p[i]=0;
	For(i,1,q){
		if(i<mx) p[i]=min(p[mid*2-i],mx-i);
		while(t[i+p[i]+1]==t[i-p[i]-1]) ++p[i];
		if(p[i]+i>mx) mx=i+p[i],mid=i;
	}
	For(i,1,q) t[i]=0;
}
int tr[N];
int tr1[N];
int tr2[N];
int ans[N];
vector<pair<int,int> > g[N],qr[N];
vector<int>pr[N];
inline int lowbit(int x){return x&(-x);}
inline void add1(int x,int k){while(x<=3*n){tr1[x]+=k;x+=lowbit(x);}}
inline int query1(int x){int res=0;while(x){res+=tr1[x];x-=lowbit(x);}return res;}
inline void add2(int x,int k){while(x<=3*n){tr2[x]+=k;x+=lowbit(x);}}
inline int query2(int x){int res=0;while(x){res+=tr2[x];x-=lowbit(x);}return res;}
inline void add(int x,int k){while(x<=3*n){tr[x]+=k;x+=lowbit(x);}}
inline int query(int x){int res=0;while(x){res+=tr[x];x-=lowbit(x);}return res;}
inline void solve(){
	n=read(),q=read();
	scanf("%s",s+1);
	For(i,1,n) t[i]=s[i];
	t[n+1]=140;
	reverse(s+1,s+n+1);
	For(i,1,n) t[i+n+1]=s[i];
	t[2*n+2]=1;
	GetSA(n+n+2);
	reverse(s+1,s+n+1);
	For(i,0,2*n) g[i].clear();
	For(i,0,4*n)pr[i].clear();
	For(i,1,q)ans[i]=0;
	For(i,1,q){
		int x=read(),y=read();
		g[x].emplace_back(y,i);
	}
	For(i,0,4*n) tr1[i]=tr2[i]=tr[i]=0;
	Rof(i,2*n+2,1){
		for(auto j:g[sa[i]]){
			if(sa[i]%2==0)ans[j.second]=query1(2*n+3-sa[i]-2)-query1(2*n+2-sa[i]-2*j.first);
			else ans[j.second]=query2(2*n+3-sa[i]-2)-query2(2*n+2-sa[i]-2*j.first);
		}
		if(sa[i]%2==1)add1(sa[i],1);
		else add2(sa[i],1);
	}
	
	manacher();
    For(i,2,n){
      	int k=p[i*2-1]>>1;
      	if(!k||s[i+k]>s[i-k-1]) continue;
      	if(i+k-1==n||i-k==1) continue;
		pr[i-k].emplace_back(i-1);
    }
    For(i,1,n){
      	for(auto j:pr[i]) add(j,1);
      	for(pair<int,int> j:g[i]) ans[j.second]-=query(i+j.first-1)-query(i-1);
    }
    
    For(i,1,q){
    	printf("%lld\n",ans[i]);
	}
}
signed main(){
	//_base=(_base<<64)/Mod;
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	int c=read(),T=read();
	while(T--){solve();}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```
