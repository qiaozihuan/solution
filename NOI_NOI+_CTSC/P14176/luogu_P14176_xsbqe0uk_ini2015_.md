考虑怎么刻画条件，我们发现对于 $k=1$ 的情况，一个位置为红色等价于说，要么我行和列上次被覆盖都是红色的，要么我有被覆盖成白色的，但是被覆盖成红色的时间戳更晚，考虑你这个东西怎么做，你发现我对于每一行每一列维护其颜色和被覆盖成白色的时间戳、被覆盖成红色的时间戳，答案就是全红的行列数量之积以及上面讲的情况，我们把每个行 / 列的红色时间戳 / 白色时间戳插到树状数组里面，每次修改时相当于二维数点，树状数组直接维护。

然后我们扩展到 $k\le 5$ 的情况，你发现我的充要条件就是行列的区间均为红色，或者存在白色的，但是另一边最早的红色时间戳也早于白色这一边最晚的白色时间戳，你考虑维护所有区间最晚的白色时间戳、最早的红色时间戳，每次修改只会影响 $k$ 个区间，和 $k=1$ 的维护方法一致。

分析一下时间复杂度时 $O(nk^2+nk\log n)$。

代码想清楚之后并不难写。
```
const int N=5e5+5;
int n,k,T;
pii hc[N],lc[N];
ll res,cl,ch;
#define lowbit(x) (x&(-x))
struct Fenwick{
	int tr[N];
	void modify(int x,int v){
		for(;x<N;x+=lowbit(x))tr[x]+=v;
	}
	int query(int x){
		int v=0;
		for(;x;x-=lowbit(x))v+=tr[x];
		return v;
	}
}t[4];
void updh(int u,int o){
	int mx=-1,mn=N;
	for(int i=u;i<=u+k-1;i++){
		if(hc[i].fi)chkmin(mn,hc[i].se);
		else chkmax(mx,hc[i].se);
	}
	if(mx==-1){
		ch+=o;
		t[1].modify(mn,o);
		res+=o*t[2].query(mn);
	}
	else{
		t[3].modify(mx,o);
		res+=o*(t[0].query(n+1)-t[0].query(mx-1));
	}
}
void updl(int u,int o){
	int mx=-1,mn=N;
	for(int i=u;i<=u+k-1;i++){
		if(lc[i].fi)chkmin(mn,lc[i].se);
		else chkmax(mx,lc[i].se);
	}
	if(mx==-1){
		cl+=o;
		t[0].modify(mn,o);
		res+=o*t[3].query(mn);
	}
	else{
		t[2].modify(mx,o);
		res+=o*(t[1].query(n+1)-t[1].query(mx-1));
	}
}
int main(){
	n=read(),k=read();
	for(int i=1;i<=n;i++)lc[i]=mkp(1,1);
	for(int i=1;i<=n;i++)hc[i]=mkp(1,1);
	ch=cl=0;
	for(int i=1;i+k-1<=n;i++)updh(i,1);
	for(int i=1;i+k-1<=n;i++)updl(i,1);
	for(int _=1;_<=n;_++){
		int w=read(),y=read(),x=read();
		if(y==0){
			for(int i=max(1,x-k+1);i<=min(x,n-k+1);i++)updh(i,-1);
			hc[x]=mkp(w,1+_);
			for(int i=max(1,x-k+1);i<=min(x,n-k+1);i++)updh(i, 1);
		}
		if(y==1){
			for(int i=max(1,x-k+1);i<=min(x,n-k+1);i++)updl(i,-1);
			lc[x]=mkp(w,1+_);
			for(int i=max(1,x-k+1);i<=min(x,n-k+1);i++)updl(i, 1);
		}
		printf("%lld\n",res+cl*ch);
	}
}
```
