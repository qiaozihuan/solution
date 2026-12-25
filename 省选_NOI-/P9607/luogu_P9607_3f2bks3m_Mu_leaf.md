笛卡尔树分治练手好题。

~~就是又卡时间又卡空间的。~~

## [思路]

需要最大值，很容易联想到笛卡尔树分治。区间 gcd 还有个不错的性质，那就是每次变化后的值一定小于当前值的一半，自然 gcd 不同的个数最多也就 $\log_{n}$ 个了。

考虑二分到当前值后面第一个 gcd 不同的下标，在这里定义 $L_{i,j}$，$R_{i,j}$ 表示以第 $i$ 个点为左端点，第 $j$ 个不同的 gcd 区间的左右端点，则如果笛卡尔树分治的左区间小于右区间则当前点 $i$ 对答案的贡献就是。

$$ a_{pos}\times G_{i,j}\times (\min(r,R_{i,j})-\max(pos,L_{i,j})+1)$$

其中 $G_{i,j}$ 表示以第 $i$ 个点为左端点，第 $j$ 个区间的 gcd。pos 表示当前区间最大值的下标。

右区间小于左区间同理。

- 注意本题内存限制较小，可以考虑左区间大于右区间的情况和右区间大于左区间的情况分开处理，这样一个数组就可以重复使用。
- 不要开 long long。
- 理论复杂度是 $O(n \log^2 n)$ 所以需要用线段树或 ST 表预处理出最大值的下标，区间 gcd，还有 $L_{i,j}$ 和 $R_{i,j}$。

--------
马蜂很丑，细节问题可以参考一下。

## Code:


```cpp
#include<bits/stdc++.h>
//#define int long long 
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'a'||ch>'z')ch=getch();while(ch>='a'&&ch<='z'){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
const int N=2e5+5,mod=1e9+7;
int ans,lg[N];
int n;
struct kkk{
	int first,second,G;
};
vector<kkk> nxt[N];
int a[N];
namespace SGT{
	#define ls (x<<1)
	#define rs (x<<1|1)
	#define mid ((l+r)>>1)
	struct Tree{
		int id;
	}tr[N*4];
	int merge(int l,int r){
		if(a[l]>a[r]) return l;
		return r;
	}
	void pushup(int x){
		tr[x].id=merge(tr[ls].id,tr[rs].id);
	}
	void build(int x,int l,int r){
		if(l==r){
			tr[x].id=l;
			return;
		}
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	int query(int x,int l,int r,int lt,int rt){
		if(l>=lt && r<=rt){
			return tr[x].id;
		}
		int ans=0;
		if(lt<=mid) ans=query(ls,l,mid,lt,rt);
		if(rt >mid) ans=merge(ans,query(rs,mid+1,r,lt,rt));
		return ans;
	}
}
namespace ST{
	int G[N][19];
	void init(){
		for(int j=1;j<=18;j++){
			for(int i=1;i<=n && i+(1<<(j-1))<=n;i++){
				G[i][j]=__gcd(G[i][j-1],G[i+(1<<(j-1))][j-1]);
			}
		}
	}
	int query(int l,int r){
		int k=lg[r-l+1];
		return __gcd(G[l][k],G[r-(1<<k)+1][k]);
	}
}
void Mod(int &x){
	if(x>=mod) x-=mod;
}

void lsolve(int l,int r){
	if(l>r) return;
	if(l==r){
		Mod(ans+=1ll*a[l]*a[l]%mod);
		return;
	}
	int pos=SGT::query(1,1,n,l,r);
	lsolve(l,pos-1);lsolve(pos+1,r); 
	if(pos-l<=r-pos){
		for(int i=l;i<=pos;i++){
			for(int j=0;j<nxt[i].size();j++){
				if(!nxt[i][j].first) break;
				if(nxt[i][j].second>=pos && nxt[i][j].first<=r){
					Mod(ans+=(1ll*a[pos]*nxt[i][j].G%mod*(min(r,nxt[i][j].second)-max(pos,nxt[i][j].first)+1)%mod));
				}
			}
		} 
	}
}
void rsolve(int l,int r){
	if(l>=r) return;
	int pos=SGT::query(1,1,n,l,r);
	rsolve(l,pos-1);rsolve(pos+1,r); 
	if(pos-l>r-pos){
		for(int i=pos;i<=r;i++){
			for(int j=0;j<nxt[i].size();j++){
				if(!nxt[i][j].first) break;
				if(nxt[i][j].first<=pos && nxt[i][j].second>=l){
					Mod(ans+=(1ll*a[pos]*nxt[i][j].G%mod*(min(pos,nxt[i][j].second)-max(l,nxt[i][j].first)+1)%mod));
				}
			}
		}
	}
}
signed main(){
	read(n);
	for(int i=2;i<=n;i++){
		lg[i]=lg[i/2]+1;
	}
	for(int i=1;i<=n;i++){
		read(a[i]);
		ST::G[i][0]=a[i];
	}
	SGT::build(1,1,n);
	ST::init();
	int p,cnt;
	for(int i=1;i<=n;i++){
		p=i,cnt=0; 
		while(p<=n){
			int l=p,r=n,res=p;
			while(l<=r){
				int md=l+r>>1;
				if(ST::query(i,md)<ST::query(i,p)) r=md-1;
				else res=md,l=md+1;
			}
			nxt[i].push_back((kkk){p,res,ST::query(i,res)});
			p=res+1;
		}
	}
	lsolve(1,n);
	for(int i=1;i<=n;i++) nxt[i].clear();
	for(int i=n;i>=1;i--){
		p=i,cnt=0;
		while(p>=1){
			int l=1,r=p,res=p;
			while(l<=r){
				int md=l+r>>1;
				if(ST::query(md,i)<ST::query(p,i)) l=md+1;
				else res=md,r=md-1;
			}
			nxt[i].push_back((kkk){res,p,ST::query(res,i)});
			p=res-1;
		}
	}
	rsolve(1,n);
	write(ans);
	flush();
}
/*
1 1 1 1
2 1 1
*/

```
