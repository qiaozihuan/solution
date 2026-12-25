# Part 1：前言
很难想象 NOI 有朝一日会出现这么简单的题，但是细节还是有一些的。

# Part 2：正文

首先考虑没有斜线怎么做，那么是直接矩形面积并。

然后考虑加上斜线。斜线不太能直接和直线一起扫描线，因此我们考虑算出所有斜线的面积，然后再算出其与所有直线相交的面积，接下来我们将这两步分开考虑。

- 斜线面积。

  注意到斜线之间相交我们是可以暴力将其合并成一条斜线的，具体而言，每次拉出两条位于同一主对角线的斜线，判断其横坐标是否相交，前者可以用 $x$ 和 $y$ 的差值判断。

- 斜线直线相交面积。

  注意到斜线和直线只会有至多一个交点，因此可以考虑枚举每一条斜线和直线，然后计算其是否有交，并 ban 掉斜线上的交点。一个细节是可能有一个点被直线多次覆盖，那么用一个 map 记一下当前有那些点已经被 ban 掉即可。

一个减少细节的方法是扫描线的时候直接动态开点线段树，这样在扫描线修改后维护答案的时候能减少不小的代码量。	

# Part 3：代码

代码是 vp 的时候写的，可能有点混乱。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define ls(k) t[k].ls
#define rs(k) t[k].rs
#define rep(i,l,r) for(int i(l);i<=(r);++i)
#define per(i,r,l) for(int i(r);i>=(l);--i)
#define eb emplace_back
#define Debug(...) fprintf(stderr,__VA_ARGS__)
int read(){
	int ans=0,flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))ans=(ans<<3)+(ans<<1)+(ch^48),ch=getchar();
	return ans*flg;
}
template<typename T>
void read(T &x){
	x=0;T flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	x*=flg;
}
template<typename T,typename... Args>
void read(T &x,Args &...args){read(x),read(args...);}
const int N=4e5+7;
int R,L,n,tot,node,cnt,tp,rt;
ll x[N],ans;
struct ScanLine{
	ll l,r,h;int mark;
	bool operator<(const ScanLine &X)const{return h<X.h;}
}line[N<<1];
struct Line{
	int xl,xr,yl,yr;
	bool mark;
}lin[10];
struct Tree{int ls,rs,sum;ll len;}t[N<<5];
void chg(int l,int r,int k,int v){
	t[k].sum+=v;
	if(t[k].sum==0){
		t[k].len=t[ls(k)].len+t[rs(k)].len;
	}else{
		t[k].len=r-l+1;
	}
}
void update(int l,int r,int &k,int ql,int qr,int v){
	// cerr<<l<<" "<<r<<" "<<ql<<" "<<qr<<endl;
	if(!k)k=++node;
	if(ql<=l&&r<=qr)return chg(l,r,k,v);
	int mid=(l+r)>>1;
	if(ql<=mid)update(l,mid,ls(k),ql,qr,v);
	if(mid<qr)update(mid+1,r,rs(k),ql,qr,v);
	return chg(l,r,k,0);
}
int main(){
	read(tp,R,L,n);
	for(int i=1,xl,xr,yl,yr;i<=n;i++){
		read(tp,xl,yl,xr,yr);
		if(tp!=3){
			x[++tot]=xl;line[tot]=(ScanLine){xl,xr,yl,1};
			x[++tot]=xr;line[tot]=(ScanLine){xl,xr,yr,-1};
		}else{
			lin[++cnt]=(Line){xl,xr,yl,yr,true};
		}
	}
	// for(int i=1;i<=cnt;i++){
	// 	cout<<lin[i].xl<<"-"<<lin[i].yl<<"-"<<lin[i].xr<<"-"<<lin[i].yr<<endl;
	// }
	auto chk=[&](int l,int p,int r){return (l<=p)&(p<=r);};
	for(int flg=1;flg;flg=0){
		for(int i=1;i<=cnt;i++){
			if(!lin[i].mark)continue;
			for(int j=1;j<=cnt;j++){
				if(!lin[j].mark)continue;
				if(i==j)continue;
				if(lin[i].xl-lin[i].yl!=lin[j].xl-lin[j].yl)continue;
				if(chk(lin[j].xl,lin[i].xl,lin[j].xr)||chk(lin[j].xl,lin[i].xr,lin[j].xr)){
					flg=1;
					lin[i].xl=min(lin[i].xl,lin[j].xl);
					lin[i].xr=max(lin[i].xr,lin[j].xr);
					lin[i].yl=min(lin[i].yl,lin[j].yl);
					lin[i].yr=max(lin[i].yr,lin[j].yr);
					lin[j].mark=0;
				}
			}
		}
	}
	int tmp=0;
	for(int i=1;i<=cnt;i++){
		if(lin[i].mark)lin[++tmp]=lin[i],ans+=lin[i].xr-lin[i].xl+1;
	}
	cnt=tmp;
	// cerr<<cnt<<endl;
	for(int i=1;i<=cnt;i++){
		map<pair<int,int>,bool>pnt;
		// cout<<lin[i].xl<<"-"<<lin[i].yl<<"-"<<lin[i].xr<<"-"<<lin[i].yr<<endl;
		for(int j=1;j<=tot;j+=2){
			int xl=line[j].l,xr=line[j].r,yl=line[j].h,yr=line[j+1].h;
			if(xl==xr){
				if(chk(yl,xl-lin[i].xl+lin[i].yl,yr)&&chk(lin[i].xl,xl,lin[i].xr)){
					// cout<<xl<<" "<<yl<<" "<<xr<<" "<<yr<<endl;
					if(!pnt.count(make_pair(xl,xl-lin[i].xl+lin[i].yl))){
						// cout<<xl<<"+"<<xl-lin[i].xl+lin[i].yl<<endl;
						pnt[make_pair(xl,xl-lin[i].xl+lin[i].yl)]=1,ans--;
					}
				}
			}else if(yl==yr){
				if(chk(xl,yl+lin[i].xl-lin[i].yl,xr)&&chk(lin[i].yl,yl,lin[i].yr)){
					// cout<<xl<<" "<<yl<<" "<<xr<<" "<<yr<<endl;
					if(!pnt.count(make_pair(yl+lin[i].xl-lin[i].yl,yl))){
						// cout<<yl+lin[i].xl-lin[i].yl<<"+"<<yl<<endl;
						pnt[make_pair(yl+lin[i].xl-lin[i].yl,yl)]=1,ans--;
					}
				}
			}
		}
		// cout<<pnt.size()<<endl;
	}
	// cout<<ans<<endl;
	for(int i=1;i<=tot;i++){
		if(line[i].mark==-1)line[i].h++;
	}
	sort(line+1,line+tot+1);
	// for(int i=1;i<=tot;i++)cout<<line[i].l<<" "<<line[i].r<<" "<<line[i].h<<" "<<line[i].mark<<endl;
	// ans=0;
	for(int i=1;i<tot;i++){
		update(1,1e9,rt,line[i].l,line[i].r,line[i].mark);
		ans+=t[1].len*(line[i+1].h-line[i].h);
		// cout<<t[1].len<<endl;
	}
	printf("%lld\n",ans);
	return 0;
}
```
