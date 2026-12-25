比较板子的后缀数组题。

考虑我们可以快速的得到 $T_i$ 的一个前缀或后缀是某个串的谐音替换,这个是可以二分长度然后用 height 找周围和他 LCP 小于等于这个长度的的有没有是某个 $S$ 的前缀或后缀的。

然后你考虑枚举一个前缀 $i$，看 $[i+1,|T|]$ 的最长一段可以和 $S$ 某个前缀匹配的，于是可以通过前缀和来判断有多少个合法的后缀。

同理的我们也可以对一个后缀做同样的事情。但我们可能还会算重（中间那一段既是某个 $S$ 的前缀，又是某个的后缀），于是考虑用主席树维护一下重复的，再减去即可。

细节可以看代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define fi first
#define se second
#define pii pair<int,int>
#define ls(x) (tr[x].l)
#define rs(x) (tr[x].r)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=2e6+5,Mod=1e9+7;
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
int n;
char S[N];
struct SuffixArray {
	int m;
	int s[N];
	int rak[N],tp[N],tag[N],sa[N];
	int height[N];
	int minsum[N][21],lg[N];
	inline int log(int pp){
		int xx=0;
		while(pp!=0){
			pp>>=1;
			xx++;
		} 
		return xx;
	}
	inline void Radix_sort(){
		for(register int i=1;i<=m;++i) tag[i]=0;
		for(register int i=1;i<=n;++i) ++tag[rak[i]];
		for(register int i=1;i<=m;++i) tag[i]+=tag[i-1];
		for(register int i=n;i>=1;--i) sa[tag[rak[tp[i]]]--]=tp[i],tp[i]=0;
	}
	inline void SA(){
		m=N-5;int p=0;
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
		For(i,1,n) minsum[i][0]=height[i]; 
	    For(j,1,19)
	        For(i,1,n-(1<<j)+1){ 
                minsum[i][j]=min(minsum[i][j-1], minsum[i+(1<<(j-1))][j-1]);
            }
        lg[0]=-1;
        For(i,1,N-5) lg[i]=lg[i/2]+1;
	}
    inline int rmq(int l,int r){
    	if(l==r) return -1e9;
        int x=rak[l],y=rak[r];
		if(x>y) swap(x,y);x++;
		int k=lg[y-x+1];
		return min(minsum[x][k],minsum[y-(1<<k)+1][k]);
    }    
}A,B;
int bg[N],ed[N];
int pre[N],pre2[N];
int pre3[N],pre4[N];
inline int calc(int x){
	
	int le=1,ri=A.rak[x]-1,L=A.rak[x];
	while(le<=ri){
		int mid=(le+ri>>1);
		if(pre[A.rak[x]]-pre[mid-1]) le=mid+1,L=mid;
		else ri=mid-1;
	}le=A.rak[x]+1,ri=n;int R=A.rak[x];
	while(le<=ri){
		int mid=(le+ri>>1);
		if(pre[mid]-pre[A.rak[x]]) ri=mid-1,R=mid;
		else le=mid+1;
	}
	return max(A.rmq(A.sa[L],x),A.rmq(A.sa[R],x));
}
inline int calc2(int x){
	
	int le=1,ri=B.rak[x]-1,L=B.rak[x];
	while(le<=ri){
		int mid=(le+ri>>1);
		if(pre2[B.rak[x]]-pre2[mid-1]) le=mid+1,L=mid;
		else ri=mid-1;
	}le=B.rak[x]+1,ri=n;int R=B.rak[x];
	while(le<=ri){
		int mid=(le+ri>>1);
		if(pre2[mid]-pre2[B.rak[x]]) ri=mid-1,R=mid;
		else le=mid+1;
	}
	return max(B.rmq(B.sa[L],x),B.rmq(B.sa[R],x));
}
int BG[N],ED[N];
pair<int,pii>z[N];
int rt[N];
struct XXX{
	int s,x,l,r;
}tr[N*20];int cnt;
void updata(int &x,int l,int r,int L,int R){
	 
	tr[++cnt]=tr[x];
	x=cnt;tr[x].s++;
	if(L<=l&&r<=R){
		tr[x].x++;
		return;
	}
	int mid=(l+r)>>1;
	if(L<=mid) updata(ls(x),l,mid,L,R);
	if(R>mid) updata(rs(x),mid+1,r,L,R);
}
int qry(int x,int y,int l,int r,int p){
	if(l==r){
		return tr[x].s-(tr[y].s);
	}int mid=(l+r)>>1,res=tr[x].x-tr[y].x;
//	cout<<x<<" "<<y<<" "<<l<<" "<<r<<" "<<tr[x].x<<" "<<tr[y].x<<endl;
	if(p<=mid) res+=qry(ls(x),ls(y),l,mid,p);
	else res+=qry(rs(x),rs(y),mid+1,r,p);
	return res;
}
int BG2[N],ED2[N],qzh[N],qzh2[N];
signed main(){
	//freopen("P2178_7.in","r",stdin);
	//freopen("zaa.out","w",stdout);
	int nn=read(),mm=read(); 
	n=0;int LEN=0;
	For(i,1,nn){
		scanf("%s",S+1);
		int len=strlen(S+1);
		BG[i]=n+1;
		For(j,1,len) A.s[++n]=S[j];
		A.s[++n]=300+i; ED[i]=n-1;
	}LEN=n;
	For(i,1,mm){
		scanf("%s",S+1);
		int len=strlen(S+1);
		bg[i]=n+1;
		For(j,1,len) A.s[++n]=S[j];
		A.s[++n]=300+nn*2+i; 
		ed[i]=n-1;
		
	}
	A.SA();
	A.GetHeight();
	For(i,1,n) B.s[i]=A.s[i];
	reverse(B.s+1,B.s+n+1);
	B.SA();
	B.GetHeight();
	For(i,1,nn)pre[A.rak[BG[i]]]=1;
	For(i,1,nn)pre2[B.rak[n-ED[i]+1]]=1;
	For(i,1,n) pre[i]+=pre[i-1];
	For(i,1,n) pre2[i]+=pre2[i-1];
	For(i,1,mm){
		ll ans=0;
		int lcp=calc(bg[i]);
		int lcs=calc2(n-ed[i]+1);
		cnt=0;
		rt[0]=rt[1]=0;
		For(j,bg[i]-2,ed[i]+2)qzh[j]=qzh2[j]=0; 
		qzh[bg[i]-1]=0;
		For(j,1,ed[i]-bg[i]+1){
			qzh[ed[i]-j+1]=0;
			if(j<=lcs||calc((ed[i]-j+1))>=j)qzh[ed[i]-j+1]=1;
		}For(j,bg[i],ed[i])qzh[j]+=qzh[j-1];
		For(j,1,ed[i]-bg[i]+1-2){
				rt[j+1]=rt[j];
			if(j<=lcp||calc2(n-(bg[i]+j-1)+1)>=j){
				int to=calc(bg[i]+j);
				int r=bg[i]+j+to-1;
				if(!to) continue;
				int l=bg[i]+j;
				if(r==ed[i])r--;
				if(l>r) continue;
				updata(rt[j+1],1,n,1,r);
				ans+=qzh[r+1]-qzh[l];
			}
		}
		qzh2[bg[i]-1]=0;
		For(j,1,ed[i]-bg[i]+1){
			qzh2[bg[i]+j-1]=0;
			if(j<=lcp||calc2(n-(bg[i]+j-1)+1)>=j)qzh2[bg[i]+j-1]=1;
		}For(j,bg[i],ed[i]+1)qzh2[j]+=qzh2[j-1];
		For(j,1,ed[i]-bg[i]+1-2)if(j<=lcs||calc((ed[i]-j+1))>=j){
			int to=calc2(n-(ed[i]-j)+1);
			int l=ed[i]-j-to+1;
			if(!to) continue;
			int r=ed[i]-j;
			if(l==bg[i]) l++;
			if(l>r) continue;
			ans-=qry(rt[r-bg[i]+1],rt[l-bg[i]+1-1],1,n,ed[i]-j);
//			cout<<"A"<<qry(rt[r-bg[i]+1],rt[l-bg[i]+1-1],1,n,ed[i]-j)<<endl;
			ans+=qzh2[r-1]-qzh2[l-2];
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
