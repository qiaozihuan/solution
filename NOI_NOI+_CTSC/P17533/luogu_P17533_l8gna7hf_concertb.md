挑战最史写法：在线两只老哥。

前面很糖，转差分后跑马拉车，奇偶一起就插 $0$ 进去，由于递增所以没事。

于是我们有了 $2n-1$ 个对称中心不同的极大回文区间：$(L,R,C,W)$，$L,R$ 代表左右边界，$C=X_L+X_R$，$W=X_R-X_L$。

考虑查询怎样使查的区间都是极大的（否则区间就不是 $O(n)$ 级别的了）。注意到只有三种。

1. 完整：要求 $l \le L,\ R\le r$，取最大 $W$。
2. 左截断：要求 $L\le l,\ C\le X_l+X_r$，取最大 $C$，答案为 $C-2X_l$。
3. 右截断：要求 $R\ge r,\ C\ge X_l+X_r$，取最小 $C$，答案为 $2X_r-C$。

用线段树的每个节点存包含的区间即可：

1. 按 $L$ 建线段树，每个节点存该 $L$ 范围内所有区间的右端点 $R$ 和前缀最大 $W$，按 $R$ 排序。查询 $L\in[l,n-1]$ 的节点，在每个节点里二分找 $R\le r$ 的位置，取前缀最大 $W$。
2. 按 $L$ 建线段树，节点存 $C$ 值并排序。查询 $L\in[0,l]$，每个节点二分找 $C\le C_q$ 的最大 $C$。
3. 按 $R$ 建线段树，节点存 $C$ 值并排序。查询 $R\in[r,n-1]$，每个节点二分找 $C\ge C_q$ 的最小 $C$。

合并的时候归并一下。

易证每棵树最多存 $O(n \log n)$ 个区间。

总时间复杂度 $O((n+q)\log^2 n)$，空间复杂度 $O(n\log n)$。

[Link](https://www.luogu.com.cn/record/301544641)

:::info[Code]{open}
```cpp
// #pragma GCC optimize("O3","unroll-loops","Ofast","no-stack-protector")
#include<bits/stdc++.h>
// #define int long long
#define endl '\n'
using namespace std;
namespace Fast_OI{
	char buf[1000000],*p1=buf,*p2=buf,obuf[1000000],*p3=obuf;
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++)
	#define putchar(x) (p3-obuf<1000000?*p3++=x:(fwrite(obuf,1,p3-obuf,stdout),p3=obuf,*p3++=x))
	int read(){
		int x=0;bool f=1;char c=getchar();
		while(!isdigit(c)){if(c=='-')f=0;c=getchar();}
		while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=getchar();
		return f?x:-x;
	}
	void putstr(const char* str){
		while(*str!='\0')putchar(*str ++); 
		putchar('\n'); 
	}
	void write(int x){
		if(x<0)putchar('-'),x=-x;
		if(x>9)write(x/10);
		putchar(x%10+48);
	} 
	void flush() { fwrite(obuf,1,p3-obuf,stdout); }
}using namespace Fast_OI;
const int N=2e5+5;
const int inf=2e9;
int n,q;
struct item{
	int l,r,c,w;
	item(int _l=0,int _r=0,int _c=0,int _w=0):l(_l),r(_r),c(_c),w(_w){}
};
vector<item> itv;
array<vector<pair<int,int> >,N<<2> tr1;
void build1(int p,int l,int r,vector<vector<item> >& v){
	if(l==r){
		tr1[p].clear();
		for(auto x:v[l])
			tr1[p].push_back(make_pair(x.r,x.w));
		sort(tr1[p].begin(),tr1[p].end());
		int nw=0;
		for(auto& x:tr1[p]){
			nw=max(nw,x.second);
			x.second=nw;
		}
		return;
	}	
	int mid=l+r>>1;
	build1(p<<1,l,mid,v);
	build1(p<<1|1,mid+1,r,v);
	auto ia=tr1[p<<1].begin(),ib=tr1[p<<1|1].begin();
	while(ia!=tr1[p<<1].end()||ib!=tr1[p<<1|1].end())
		if(ib==tr1[p<<1|1].end()||(ia!=tr1[p<<1].end()&&ia->first<=ib->first))
			tr1[p].push_back(*ia),ia++;
		else	tr1[p].push_back(*ib),ib++;
	int nw=0;
	for(auto& x:tr1[p]){
		nw=max(nw,x.second);
		x.second=nw;
	}
	return;
}
int qry1(int p,int l,int r,int x,int y,int lim){
	if(l>y||r<x)	return 0;
	if(x<=l&&r<=y){
		int lo=0,hi=tr1[p].size();
		while(lo<hi){
			int mid=lo+hi>>1;
			if((tr1[p].begin()+mid)->first<=lim)
				lo=mid+1;
			else	hi=mid;
		}
		if(lo==0)	return 0;
		return (tr1[p].begin()+lo-1)->second;
	}
	int mid=l+r>>1;
	return max(qry1(p<<1,l,mid,x,y,lim),qry1(p<<1|1,mid+1,r,x,y,lim));
}
array<vector<int>,N<<2> tr2;
void build2(int p,int l,int r,vector<vector<item> >& v){
	if(l==r){
		tr2[p].clear();
		for(auto x:v[l])
			tr2[p].push_back(x.c);
		sort(tr2[p].begin(),tr2[p].end());
		return;
	}
	int mid=l+r>>1;
	build2(p<<1,l,mid,v);
	build2(p<<1|1,mid+1,r,v);
	auto ia=tr2[p<<1].begin(),ib=tr2[p<<1|1].begin();
	while(ia!=tr2[p<<1].end()||ib!=tr2[p<<1|1].end())
		if(ib==tr2[p<<1|1].end()||(ia!=tr2[p<<1].end()&&*ia<=*ib))
			tr2[p].push_back(*ia),ia++;
		else	tr2[p].push_back(*ib),ib++;
	return;
}
int qry2(int p,int l,int r,int x,int y,int lim){
	if(l>y||r<x)	return -inf;
	if(x<=l&&r<=y){
		int lo=0,hi=tr2[p].size();
		while(lo<hi){
			int mid=lo+hi>>1;
			if(*(tr2[p].begin()+mid)<=lim)
				lo=mid+1;
			else	hi=mid;
		}
		if(lo==0)	return -inf;
		return *(tr2[p].begin()+lo-1);
	}
	int mid=l+r>>1;
	return max(qry2(p<<1,l,mid,x,y,lim),qry2(p<<1|1,mid+1,r,x,y,lim));
}
array<vector<int>,N<<2> tr3;
void build3(int p,int l,int r,vector<vector<item> >& v){
	if(l==r){
		tr3[p].clear();
		for(auto x:v[l])
			tr3[p].push_back(x.c);
		sort(tr3[p].begin(),tr3[p].end());
		return;
	}
	int mid=l+r>>1;
	build3(p<<1,l,mid,v);
	build3(p<<1|1,mid+1,r,v);
	auto ia=tr3[p<<1].begin(),ib=tr3[p<<1|1].begin();
	while(ia!=tr3[p<<1].end()||ib!=tr3[p<<1|1].end())
		if(ib==tr3[p<<1|1].end()||(ia!=tr3[p<<1].end()&&*ia<=*ib))
			tr3[p].push_back(*ia),ia++;
		else	tr3[p].push_back(*ib),ib++;
	return;
}
int qry3(int p,int l,int r,int x,int y,int lim){
	if(l>y||r<x)	return inf;
	if(x<=l&&r<=y){
		int lo=0,hi=tr3[p].size();
		while(lo<hi){
			int mid=lo+hi>>1;
			if(*(tr3[p].begin()+mid)<lim)
				lo=mid+1;
			else	hi=mid;
		}
		if(lo==tr3[p].size())	return inf;
		return *(tr3[p].begin()+lo);
	}
	int mid=l+r>>1;
	return min(qry3(p<<1,l,mid,x,y,lim),qry3(p<<1|1,mid+1,r,x,y,lim));
}
array<int,N<<1> a,b,p;
signed main(){
	// freopen("in.in","r",stdin);
	// freopen("out.out","w",stdout);
	n=read();
	for(int i=1;i<=n;i++)
		a[i]=read();
	b[0]=-1;
	for(int i=1;i<n;i++)
		b[i*2]=a[i+1]-a[i];
	for(int i=1,r=0,mid=0;i<2*n;i++){
		if(i<=r)	p[i]=min(p[mid*2-i],r-i+1);
		while(b[i-p[i]]==b[i+p[i]])
			p[i]++;
		if(i+p[i]>r)	r=i+p[i]-1,mid=i;
	}
	for(int i=1;i<2*n;i++){
		int l=(i-p[i]+2)/2;
		int r=(i+p[i]-1)/2+1;
		if(l>=1&&r<=n&&l<=r)
			itv.push_back(item(l,r,a[l]+a[r],a[r]-a[l]));
	}
	vector<vector<item> > L(n+1),R(n+1);
	for(auto it:itv){
		L[it.l].push_back(it);
		R[it.r].push_back(it);
	}
	build1(1,1,n,L);
	build2(1,1,n,L);
	build3(1,1,n,R);
	q=read();
	while(q--){
		int l=read(),r=read(),ans=0;
		int c=a[l]+a[r];
		ans=max(ans,qry1(1,1,n,l,n,r));
		int res=qry2(1,1,n,1,l,c);
		if(res-2ll*a[l]>ans)
			ans=res-2*a[l];
		res=qry3(1,1,n,r,n,c);
		if(2ll*a[r]-res>ans)
			ans=2*a[r]-res;
		write(ans),putchar('\n');
	}
	flush();
	return 0;
}
```
:::
