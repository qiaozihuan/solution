给出一种比较好想的 SA 算法。

就是我们发现满足条件的答案，要么是两个不相交但是字符串相同的两个区间，要么是删掉一个区间后两边合并出现了一个新的串和删掉的那个串相等。

对于前面那一个我们是非常容易进行维护的，我们可以二分，如果一个答案为 $i$，那么 $i-1$ 也一定是合法的，然后用 hash 加 map 判断这个长度有没有重复出现过，注意要处理一下两个串不能相交。

对于第二种情况，我们需要考虑一下。我们发现只有 $AABB$ 这种才合法，那么这就是一个经典的问题，我们可以仿照[P1117 [NOI2016] 优秀的拆分](https://www.luogu.com.cn/problem/P1117)的方法，先把这个东西拆成 $AA$，我们可以枚举这个区间的长度 $x$，然后从 $x$ 开始每 $x$ 设立一个关键点，然后可以得知 $AA$（$A$ 的长度是我们枚举的那个长度 $x$）中两个 $A$ 都一定有一个关键点，于是我们可以通过看关键点 $i,i+x$ 来看有哪些合法的位置，往前找两个相邻的关键点有最长的相同的位置 $lcp$，往后找两个关键点最长往后相同的位置 $lcs$，然后我们就可以判断有哪些长度为 $x$ 的区间符合条件了，就是 $[i-lcs+1,i+lcp-x]$ 以这些为开头的长度为 $2*x$ 的串都是 $AA$ 形式的串，相似的，我们也可以得出 $[i-lcp+x\times 2,i+lcp-1+2\times 2]$ 结尾的是 $AA$ 串，所以我们就可以用线段树进行维护以某个位置为开头或结尾的 $AA$ 串最长的长度，然后就可以记录答案了。

## Code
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
const int N=1e6+5;
const int base=29,Mod=1e9+7;
const int base1=37,Mod1=998244353;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,m,t,lg[N];
struct SuffixArray {
	char s[N];
	int rak[N],tp[N],tag[N],sa[N];
	int height[N];
	int minsum[N][21];
	inline int log(int pp){
		int xx=0;
		while(pp!=0){
			pp>>=1;
			xx++;
		} 
		return xx;
	}
	inline void init(){
		memset(minsum,0,sizeof(minsum));
		memset(tp,0,sizeof(tp));
		memset(rak,0,sizeof(rak));
		memset(tag,0,sizeof(tag));
		memset(sa,0,sizeof(sa));
		memset(height,0,sizeof(height));
	}
	inline void Radix_sort(){
		for(register int i=1;i<=m;++i) tag[i]=0;
		for(register int i=1;i<=n;++i) ++tag[rak[i]];
		for(register int i=1;i<=m;++i) tag[i]+=tag[i-1];
		for(register int i=n;i>=1;--i) sa[tag[rak[tp[i]]]--]=tp[i],tp[i]=0;
	}
	inline void SA(){
		m=150;int p=0;
	    For(i,0,m) tag[i]=0;
		For(i,1,n) rak[i]=(int)s[i];
		For(i,1,n)++tag[rak[i]];
		For(i,1,m) tag[i]+=tag[i-1];
		Rof(i,n,1) sa[tag[rak[i]]--]=i;
		for(int k=1;k<=n;k<<=1){
			p=0;
	        For(i,0,m) tag[i]=tp[i]=0;
			For(i,n-k+1,n) tp[++p]=i;
			For(i,1,n)if(sa[i]>k)tp[++p]=sa[i]-k;
			For(i,1,m) tag[i]=0;
			For(i,1,n)tag[rak[i]]++;
			For(i,1,m) tag[i]+=tag[i-1];
			Rof(i,n,1) sa[tag[rak[tp[i]]]--]=tp[i],tp[i]=0;
			swap(rak,tp);
			rak[sa[1]]=1;
			p=1;
			For(i,2,n)
				rak[sa[i]]=(tp[sa[i-1]]==tp[sa[i]]&&tp[sa[i-1]+k]==tp[sa[i]+k])?p:++p;
			m=p;
		}
	}
	inline void GetHeight(){
		int k=0;
	    For(i,1,n){
	        if(k) k--;
	        while(s[i+k]==s[sa[rak[i]-1]+k]) ++k;
	        height[rak[i]]=k;
	    }
	}
	inline void RMQ(int num){ 
		For(i,1,n) minsum[i][0]=height[i]; 
	    For(j,1,19)
	        For(i,1,num-(1<<j)+1){ 
                minsum[i][j]=min(minsum[i][j-1], minsum[i+(1<<(j-1))][j-1]);
            }
	}
    inline int rmq(int l,int r){
        int x=rak[l],y=rak[r];
		if(x>y) swap(x,y);x++;
		int k=lg[y-x+1];
		return min(minsum[x][k],minsum[y-(1<<k)+1][k]);
    }    
}A,B;
struct Segment_Tree{
int tr[N],lz[N];
inline void down(int x,int k){tr[x]=max(tr[x],k),lz[x]=max(lz[x],k);}
inline void pushdown(int x){
	if(!lz[x]) return;
	down(ls(x),lz[x]);down(rs(x),lz[x]);
	return;
}
void updata(int x,int l,int r,int L,int R,int k){
	if(L<=l&&r<=R){down(x,k);return ;}
	pushdown(x);int mid=(l+r)>>1;
	if(L<=mid) updata(ls(x),l,mid,L,R,k);
	if(R>mid) updata(rs(x),mid+1,r,L,R,k);
}
int qry(int x,int l,int r,int p){
	if(l==r)return tr[x];
	pushdown(x);int mid=(l+r)>>1;
	if(p<=mid) return qry(ls(x),l,mid,p);
	return qry(rs(x),mid+1,r,p);
}
}t1,t2;
inline void solve(){
	For(i,1,n){
		for(int j=i;j+i<=n;j+=i){
			int lcp=A.rmq(j,j+i),lcs=B.rmq(n-j+1,n-j-i+1);
			lcs=min(lcs,i);lcp=min(lcp,i); 
			int len=lcp+lcs-i;
			if(lcp+lcs-1>=i){
				t2.updata(1,1,2*n,j-lcs+1,j-lcs+len,i);
				t1.updata(1,1,2*n,j-lcs+(i<<1),j-lcs+(i<<1)+len-1,i);

			}
		}
	}
}
int hsh[N],mi[N],hsh1[N],mi1[N];
unordered_map<int,bool>mp,mp1;
inline int gethsh(int l,int r){
	return (hsh[r]-hsh[l-1]*mi[r-l+1]%Mod+Mod)%Mod;
}
inline int gethsh1(int l,int r){
	return (hsh1[r]-hsh1[l-1]*mi1[r-l+1]%Mod1+Mod1)%Mod1;
}
inline bool check(int x){mp.clear();mp1.clear();
	For(i,x,n){
		if(i-2*x+1>0){
			mp[gethsh(i-2*x+1,i-x)]=1;
			mp1[gethsh1(i-2*x+1,i-x)]=1;
		}
		int f=gethsh(i-x+1,i),f1=gethsh1(i-x+1,i);
		if(mp[f]==1&&mp1[f1]==1){
			return 1;
		}
	}
	return 0;
}
char ss[N];
signed main(){
//	freopen("brisanje.in.3a","r",stdin);
	//freopen(".out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	lg[0]=-1;mi[0]=1;mi1[0]=1;
	For(i,1,N-5) lg[i]=lg[i>>1]+1;
	For(i,1,N-5)mi[i]=mi[i-1]*base%Mod;
	For(i,1,N-5)mi1[i]=mi1[i-1]*base1%Mod1;
	scanf("%s",ss+1);
	n=strlen(ss+1);
	For(i,1,n) hsh[i]=(hsh[i-1]*base+ss[i]-'a'+1)%Mod;
	For(i,1,n) hsh1[i]=(hsh1[i-1]*base1+ss[i]-'a'+1)%Mod1;
	memcpy(A.s,ss,sizeof(ss));
	reverse(ss+1,ss+n+1);
	memcpy(B.s,ss,sizeof(ss));
	A.SA();A.GetHeight();A.RMQ(n);
	B.SA();B.GetHeight();B.RMQ(n);
	solve(); 
	int ans=0;
	For(i,1,n-1){
		ans=max(ans,t1.qry(1,1,2*n,i)+t2.qry(1,1,2*n,i+1));
	}
	int l=ans+1,r=n;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)){
			ans=max(ans,mid);
			l=mid+1;
		}else r=mid-1;
	}
	printf("%lld\n",ans);
	
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```
