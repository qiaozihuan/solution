这道根号分治有点牛，考场上只会 $45$ 分（太菜了）。

由于限制条件时相邻的数相同，发现每次修改之后只有 $l-1,l$ 和 $r,r+1$ 这两个位置的相同情况可能会发生改变，所以我们可以考虑对于原序列进行差分，设 $b_i=a_i-a_{i-1}$，那么对于一个操作 $(l,r,k)$ 需要更改为 $b_{l}\gets b_l+k,b_{r+1}\gets b_{r+1}-k$，如果某个位置变为 $0$ 了，说明它和它前面的那个数相等了。

我们设长度为 $i$ 满足条件的个数为 $f_i$，我们对于 $b$ 这个序列的一段极长非 $0$ 的一段长度为 $k$ 区间，我们就有这样的贡献 $\forall 1\le i\le k,f_i\gets f_i+(k-i+1)$。那么发现原序列其实应该是一段一段的等差数列（因为等差数列加等差数列还是等差数列）。

我们设一个不可重集合 $S$ 表示当前所有不同的极长非 $0$ 段的长度的集合，假设元素为 $S_1,S_2,\dots,S_{|S|}$，那么 $[1,S_1],[S_1+1,S_2],\dots [S_{|S|-1}+1,S_{|S|}]$ 都是等差数列。

由于 $\sum len=n$，所以不同的 $len$ 的个数只有 $\sqrt{n}$ 种情况，我们的等差数列就是只有 $\sqrt{n}$ 段。

于是我们可以考虑根号分治，对于所有 $len\le \sqrt{n}$ 的位置我们可以直接用等差数列暴力求，对于 $len\ge \sqrt n$ 的情况，物品们发现最多之后有 $\sqrt{n}$ 个，也就是说公差最多为 $\sqrt{n}$，我们可以预处理，记 $f_{i,j}$ 表示等差数列的开头是 $i$，公差是 $j$，其中算的值为：$i\oplus (i-j)\oplus\dots\oplus (i-\lfloor{\frac{i}{j}}\rfloor\times j)$。 

由于前面的等差数列其实受后面的影响的，所以我们从大到小地枚举每个长度，记录当前等差数列的公差，上一个等差数列的开头，以及这段等差数列的长度，就可以维护出来这段区间的等差数列了。

我们只需要用 set 维护出现过的所有长度，以及 $0$ 出现的位置（每次区间操作需要将这个位置左右两边拆开或者合并，需要记录 $0$ 的位置找左右区间的长度），再维护每个长度的个数，随便搞一下就行了。

时间复杂度：$O(Q\sqrt{n}+Q\log n)$。

```cpp
#include<bits/stdc++.h>
//#define int long long
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=2e5+5,Mod=998244353,B=4;
char buf[(1<<21)+5],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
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
int n,Q;
int a[N],b[N];
set<int>gg,len;//0,len
short cnt[N];
int f[N][B+1];
inline void updata(int x,int k){
	if(k==0) return;
	if(a[x]==0){
		auto l=gg.lower_bound(x),r=l;
		l--;r++;
		int lenl=x-*l,lenr=*r-x;
		cnt[lenl]--;
//		cout<<1<<*l<<*r<<lenl<<" "<<lenr<<endl;
		if(cnt[lenl]==0) len.erase(-lenl);
		cnt[lenr]--;
		if(cnt[lenr]==0) len.erase(-lenr);cnt[lenl+lenr]++;
		if(cnt[lenr+lenl]==1) len.insert(-lenr-lenl);
		gg.erase(x);
	}
	a[x]+=k;
	if(a[x]==0){
		auto l=gg.lower_bound(x),r=l;
		l--;
		int lenl=x-*l,lenr=*r-x;
		cnt[lenl]++;
//		cout<<*l<<*r<<lenl<<" "<<lenr<<endl;
		if(cnt[lenl]==1) len.insert(-lenl);cnt[lenr]++;
		if(cnt[lenr]==1) len.insert(-lenr);cnt[lenl+lenr]--;
		if(cnt[lenr+lenl]==0) len.erase(-lenr-lenl);
		gg.insert(x);
	}
}
int nxt[N],tot;
inline void solve(){
	n=read(),Q=read();
	gg.insert(1);gg.insert(n+1);
	For(i,1,n)b[i]=read(),a[i]=b[i]-b[i-1];
	int lenth=0;
	For(i,1,n+1){
//		cout<<a[i]<<" ";
		if(a[i]==0){
			gg.insert(i);
			cnt[lenth]++;
			len.insert(-lenth);
			lenth=1;
		}
		else lenth++;
	}
	For(d,1,B){
		For(i,1,d) f[i][d]=i;
		For(i,d+1,n) f[i][d]=i^f[i-d][d];
	}
	int cha=0,ans=0,all=0;
	tot=0;
	for(auto ts:len) nxt[++tot]=-ts;
	int cntt=0;
	for(auto ts:len){
		int i=-ts;
		cntt++;
		int le=(i-nxt[cntt+1]);
		cha+=cnt[i];
//		cout<<le<<" "<<cha<<" "<<i<<endl;
		if(cha<=B) ans^=f[all+cha*le][cha]^f[all][cha];
		else For(j,1,le) ans^=(all+j*cha);
		all+=cha*le; 
	}
	printf("%d\n",ans);
	while(Q--){
		int l=read(),r=read(),k=read();
		if(l!=1)updata(l,k);
		if(r+1!=n+1)updata(r+1,-k);
		cha=0,ans=0,all=0;
		tot=0;
		for(auto ts:len) nxt[++tot]=-ts;
		nxt[tot+1]=0;
		cntt=0;
		for(auto ts:len){
			int i=-ts;
			cntt++;
			int le=(i-nxt[cntt+1]);
			cha+=cnt[i];
//		cout<<le<<" "<<cha<<" "<<i<<nxt[cntt+1]<<endl;
			if(cha<=B) ans^=f[all+cha*le][cha]^f[all][cha];
			else For(j,1,le) ans^=(all+j*cha);
			all+=cha*le; 
//			cout<<ans<<endl;
		}
		printf("%d",ans);puts("");
	}
}
signed main(){
	//_base=(_base<<64)/Mod;
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	int T=1;
	while(T--){solve();}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}


```
