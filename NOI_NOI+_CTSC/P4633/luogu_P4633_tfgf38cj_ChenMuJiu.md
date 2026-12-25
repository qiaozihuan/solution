## 1. Description

给定 $n$ 个互不相交的多边形，多边形的边平行于 $x$ 轴或 $y$ 轴，询问每个多边形被多少个多边形包含。

## 2. Solution

一道比较经典的题了，看到这种边与坐标轴平行的多边形问题，我们一般考虑扫描线来解决。

首先我们要把一个多边形所有会被扫描线扫到的边给求出来，横边或者竖边均可，我比较习惯用竖边（注意这里的点是逆时针给出，求竖边需要翻转整个数组），这里假定已经把所有点都存下来了。

第一步，找到所有点中 $x$ 坐标和 $y$ 坐标均最小的点，然后以这个点作为第一个点，平移整个数组，那么竖边就是第 $2k+1$ 个点和第 $2k+2$ 个点构成的边了。接着我们需要解决这条边是加入还是删除的，显然，如果这条边是向上的，也就是第 $2k+1$ 个点的 $y$ 坐标小于第 $2k+2$ 个点的 $y$ 坐标，那么这条边就是加入的，否则，这条边就是删除的，不理解的可以自己从右下角开始画一个多边形看看。

然后就是扫描线了，当一个多边形的第一条边加入的时候记录这个多边形的答案，当然重复记录也是可以的。

如何记录？由于多边形互不相交，所以多边形之间只有相交或者相离两种情况，因而包含一个多边形的多边形数量就是这条边的覆盖次数的最大值。

不过需要注意一点，这里应该在同一个 $x$ 坐标的线都查询完了之后再修改（不过因为多边形不交所以也不会出锅了）。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=4e4+5,M=2e5+5,K=10005;
int n,ans,m,totx,toty;
int x[K],dep[N],tmpy[M],tmpx[M],L[N],R[N];
pii point[K],shape[M];
struct Query{
	int l,r,idx,tp;
};
vector<Query>b[N];
struct Segment_tree{
	int mx[M<<2],tag[M<<2];
	#define ls p<<1
	#define rs p<<1|1
	#define mid (l+r>>1)
	void pushup(int p){
		mx[p]=max(mx[ls],mx[rs]);
	}
	void Tag(int p,int v){
		mx[p]+=v;
		tag[p]+=v;
	}
	void pushdown(int p){
		Tag(ls,tag[p]);
		Tag(rs,tag[p]);
		tag[p]=0;
	}
	void change(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R)return Tag(p,v);
		pushdown(p);
		if(mid>=L)change(ls,l,mid,L,R,v);
		if(mid<R)change(rs,mid+1,r,L,R,v);
		pushup(p);
	}
	int query(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return mx[p];
		pushdown(p);
		if(mid>=L&&mid<R)return max(query(ls,l,mid,L,R),query(rs,mid+1,r,L,R));
		if(mid>=L)return query(ls,l,mid,L,R);
		return query(rs,mid+1,r,L,R);
	}
	#undef ls
	#undef rs
	#undef mid
}Set;
void init(int k,int idx){
	reverse(point+1,point+k+1);
	int mix=0x3f3f3f3f,miy=0x3f3f3f3f,p=0;
	for(int i=1;i<=k;i++){
		if(mix>point[i].first){
			mix=point[i].first;
			miy=point[i].second;
			p=i;
		}else if(mix==point[i].first&&miy>point[i].second){
			miy=point[i].second;
			p=i;
		}
	}
	L[idx]=R[idx-1]+1;
	int r=R[idx-1];
	for(int i=p;i<=k;i++)shape[++r]=point[i];
	for(int i=1;i<p;i++)shape[++r]=point[i];
	R[idx]=r;
}	
signed main(){
	read(n);
	for(int i=1,k;i<=n;i++){
		read(k);
		for(int j=1;j<=k;j++){
			read(x[j]);
			if(j&1){
				point[j-1]={x[j],x[j-1]};
				tmpx[++totx]=x[j];
			}else{
				point[j-1]={x[j-1],x[j]};
				tmpy[++toty]=x[j];
			}
		}
		point[k]={x[1],x[k]};
		init(k,i);
	}
	sort(tmpx+1,tmpx+totx+1);
	totx=unique(tmpx+1,tmpx+totx+1)-tmpx-1;
	sort(tmpy+1,tmpy+toty+1);
	toty=unique(tmpy+1,tmpy+toty+1)-tmpy-1;
	for(int i=1,x,l,r;i<=n;i++){
		for(int j=L[i];j<=R[i];j+=2){
			x=lower_bound(tmpx+1,tmpx+totx+1,shape[j].first)-tmpx;
			l=lower_bound(tmpy+1,tmpy+toty+1,shape[j].second)-tmpy;
			r=lower_bound(tmpy+1,tmpy+toty+1,shape[j+1].second)-tmpy;
			if(l>r)b[x].push_back({r,l,i,-1});
			else b[x].push_back({l,r,i,1});
		}
	}
	for(int i=1;i<=totx;i++){
		for(Query tmp:b[i]){
			if(dep[tmp.idx])continue;
			dep[tmp.idx]=Set.query(1,1,toty,tmp.l,tmp.r)+1;
			tomax(ans,dep[tmp.idx]);
		}
		for(Query tmp:b[i])
			Set.change(1,1,toty,tmp.l,tmp.r,tmp.tp);
	}
	write(ans);
}
```
