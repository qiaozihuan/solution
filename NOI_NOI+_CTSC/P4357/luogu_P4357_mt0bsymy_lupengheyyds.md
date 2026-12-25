此题正解是旋转卡壳。虽然 KD 树过不了最后一个 Hack 但由于此题有 KD 树的标签，所以还是讲讲思路。
## KD树
对于每个点，求距离这个点的最远的 k 个点。放入容量为 k 的小根堆。堆顶为答案。

随机情况复杂度 $\mathcal O(nk\log n)$，最坏情况复杂度 $\mathcal O(n^2k)$。

代码：
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int szl=1e5+5,K=2;
int kdnow;
struct Node{
	int mx[K],mn[K],dim[K],ls,rs;
	bool operator<(const Node &tmp)const{
		return dim[kdnow]<tmp.dim[kdnow];
	}	
	#define mx(x) kdt[x].mx
	#define mn(x) kdt[x].mn
	#define dim(x) kdt[x].dim
	#define ls(x) kdt[x].ls
	#define rs(x) kdt[x].rs
}kdt[szl];
int n,k,root;
inline void Up(int p){
	for(int i=0;i<K;i++){
		mn(p)[i]=mx(p)[i]=dim(p)[i];
		if(ls(p)){
			mn(p)[i]=min(mn(p)[i],mn(ls(p))[i]);
			mx(p)[i]=max(mx(p)[i],mx(ls(p))[i]);
		}
		if(rs(p)){
			mn(p)[i]=min(mn(p)[i],mn(rs(p))[i]);
			mx(p)[i]=max(mx(p)[i],mx(rs(p))[i]);
		}
	}
	return;
}
int Build(int l,int r,int d){
	if(l>r)return 0;
	int mid=l+r>>1;
	kdnow=d;
	nth_element(kdt+l,kdt+mid,kdt+r+1);
	ls(mid)=Build(l,mid-1,d^1);
	rs(mid)=Build(mid+1,r,d^1);
	Up(mid);
	return mid;
}
bool alrdy[szl];
int fp,ans,lns;
vector<int> tmp;
priority_queue<long long,vector<long long>,greater<long long> > pq;//只关注其中一端的有序序列 
inline long long Sqar(int val){
	return val*val;
}
inline long long Dis(int q[K],int p[K]){
	return Sqar(q[0]-p[0])+Sqar(q[1]-p[1]);
}
inline long long MaxDis(int p,int dim[K]){
	int dis=0;
	for(int i=0;i<K;i++)dis+=Sqar(max(mx(p)[i]-dim[i],dim[i]-mn(p)[i]));
	return dis;
}
inline int MinDis(int p,int dim[K]){
	int dis=0;
	for(int i=0;i<K;i++)dis+=Sqar(max(max(dim[i]-mx(p)[i],0ll),max(mn(p)[i]-dim[i],0ll)));
	return dis;
}
inline bool Ok(int p,int dim[K]){
	if(MinDis(p,dim)>lns)return false;
	if(MaxDis(p,dim)<ans)return false;
	return true;
}
void Search(int l,int r,int dim[K]){//目前最大值 
	if(l>r)return;
	int mid=l+r>>1;
	int dis=Dis(dim,dim(mid));
	if(!alrdy[mid]&&ans<Dis(dim,dim(mid)))fp=mid,ans=Dis(dim,dim(mid));
	if(Ok(ls(mid),dim))Search(l,mid-1,dim);
	if(Ok(rs(mid),dim))Search(mid+1,r,dim);
	return;
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>dim(i)[0]>>dim(i)[1];
	root=Build(1,n,0);
	for(int i=1;i<=n;i++){
		for(int tm:tmp)alrdy[tm]=false;
		lns=LONG_LONG_MAX;
		for(int j=1;j<=k;j++){
			ans=0;
			Search(1,n,dim(i));
			if(pq.size()==2*k&&ans<pq.top())break;
			pq.push(ans);
			if(pq.size()>2*k)pq.pop();
			alrdy[fp]=true;
			tmp.push_back(fp);
			lns=ans;
		}
	}
	cout<<pq.top();
	return 0;
}
```

## 旋转卡壳
每次找出最远点对，将这两个点与所有点的距离放入容量为 k 的小根堆，进行 k 次。堆顶为答案。

代码：
```
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int NN=1e5+5;
struct V{
	int x,y;
	V operator+(V b){return {x+b.x,y+b.y};}
	V operator-(V b){return {x-b.x,y-b.y};}
	int operator*(V b){return {x*b.x+y*b.y};}
	int operator^(V b){return {x*b.y-y*b.x};}
	bool operator<(V b){return x!=b.x?x<b.x:y<b.y;}
	void read(int i){cin>>x>>y;return;}
	int len2(){return x*x+y*y;}
}v[NN];
int n,k;
typedef pair<V,int> pa;
struct Stack{
	pa st[NN];
	int tp;
	void push(V x,int i){st[++tp]={x,i};}
	void pop(){tp--;}
	V top(){return st[tp].first;}
	V top2(){return st[tp-1].first;}
	int size(){return tp;}
	void clear(){tp=0;}
	V&operator[](int x){return st[x].first;}
}st;
void TB(){
	st.clear();
	if(n<2)return;
	sort(v+1,v+1+n);	
	for(int i=1;i<=n;i++){
		while(st.size()>=2&&((st.top()-st.top2())^(v[i]-st.top2()))<=0)st.pop();
		st.push(v[i],i);
	}
	int sz=st.size()-1;//去掉链接重复的 
	for(int i=n;i>=1;i--){
		while(st.size()-sz>=2&&((st.top()-st.top2())^(v[i]-st.top2()))<=0)st.pop();
		st.push(v[i],i);
	}
	st.pop();//弹掉最后重复的 
	return;
}
priority_queue<int,vector<int>,greater<int> > q;
void XZQQ(){
	int ans=0,posi,posj;
	if(st.size()<2)return;
	for(int i=1,j=2;i<=st.size();i++){
		V ve=st[i%st.size()+1]-st[i];
		while((ve^(st[j%st.size()+1]-st[i]))>(ve^(st[j]-st[i])))j=j%st.size()+1;
		if((st[i]-st[j]).len2()>ans)ans=(st[i]-st[j]).len2(),posi=st.st[i].second,posj=st.st[j].second;
		if((st[i%st.size()+1]-st[j]).len2()>ans)ans=(st[i%st.size()+1]-st[j]).len2(),posi=st.st[i%st.size()+1].second,posj=st.st[j].second;
	}
	for(int i=1;i<=n;i++){
		if(i==posi||i==posj)continue;
		q.push((v[i]-v[posi]).len2()),q.push((v[i]-v[posj]).len2());
		while(q.size()>k)q.pop();
	}
	q.push(ans);while(q.size()>k)q.pop();
	if(posi>posj)swap(posi,posj);
	swap(v[n],v[posj]);n--;
	swap(v[n],v[posi]);n--;
	return;
}
signed main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++)v[i].read(i);
	for(int i=1;i<=k;i++)TB(),XZQQ();
	cout<<q.top();
	return 0;
}
```
