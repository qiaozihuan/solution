难度在绿吧。

倒闭了，白学了。

## 分析

首先将学生按照高度从小到大排序，那么显然的是，每个班第 $2i$ 和第 $2i+1$ 个人分在一个桌子最优。不同班相对位置一样的同学分在一个桌子最优。

所以现在得到了一个 $O(nk)$ 的做法，枚举第 $2i$ 和第 $2i+1$ 个同学，那么对于一个桌子，可以 $O(m\log k)$ 地求出每个班这两个位置的同学产生的代价。 最后选代价最小的桌子即可。不难发现 $(2i,2i+1)$ 选择的桌子 $x$ 和 $(2(i-1),2(i-1)+1)$ 选择的桌子 $x'$，存在 $x\ge x'$（这里我们将被包含的区间删掉后按照 $L_i$ 排序）。因为对于每个班，编号大的同学身高更大，而如果他选择右端点小的桌子更有则比他身高小的同学也选那个桌子不劣。

所以这玩意有单调性，分治维护即可。时间复杂度 $O(nm\log n\log k)$。

## 代码

```cpp
const int N=1e6+10;
int n,m,k;
pii a[N],b[N];
int c[N],d[N];
vector<int> v[N];
int res=0;
int t1[N],t2[N],t3[N];

il void work(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=l+r>>1;
	int id=L,Min=1e18;
	int xl=2*(mid-1),ir=2*(mid-1)+1;
	for(re int i=L-1;i<=R;++i) t1[i]=t2[i]=t3[i]=0;
	for(re int j=1;j<=m;++j){
		int x=v[j][xl];
		int y=v[j][ir];
		int id1=lower_bound(d+1,d+k+1,x)-d;
		--id1;
		if(id1&&id1>=L) --t1[max(1ll,L)],++t1[id1+1],t3[max(1ll,L)]+=x,t3[id1+1]-=x;
		id1=lower_bound(d+1,d+k+1,y)-d;
		--id1;
		if(id1&&id1>=L) --t1[max(1ll,L)],++t1[id1+1],t3[max(1ll,L)]+=y,t3[id1+1]-=y;
		int id2=lower_bound(c+1,c+k+1,x)-c;
		if(id2<=k&&id2<=R) ++t2[max(id2,L)],--t2[min(R+1,k+1)],t3[max(id2,L)]-=x,t3[min(R+1,k+1)]+=x;
		id2=lower_bound(c+1,c+k+1,y)-c;
		if(id2<=k&&id2<=R) ++t2[max(id2,L)],--t2[min(R+1,k+1)],t3[max(id2,L)]-=y,t3[min(R+1,k+1)]+=y;		
	}
	for(re int x=L;x<=R;++x){
		int Sum=0;
		t1[x]+=t1[x-1],t2[x]+=t2[x-1],t3[x]+=t3[x-1];
		Sum=t1[x]*d[x]+t2[x]*c[x]+t3[x];
		if(Sum<Min) Min=Sum,id=x;
	}
	res+=Min;
	work(l,mid-1,L,id);
	work(mid+1,r,id,R);
	return ;
}

il void solve(){
	m=rd,n=rd,k=rd;
	for(re int i=1;i<=k;++i) a[i]={rd,rd};
	sort(a+1,a+k+1,[](pii x,pii y){
		if(x.x!=y.x) return x.x<y.x;
		return x.y<y.y;
	});
	int lst=0,len=0;
	for(re int i=1;i<=k;++i){
		if(i==1) b[++len]=a[i],lst=max(lst,a[i].y);
		else if(a[i].y>lst) lst=a[i].y,b[++len]=a[i];
	}
	k=len;
	for(re int i=1;i<=len;++i) a[i]=b[i],c[i]=a[i].x,d[i]=a[i].y;
	for(re int i=1;i<=m;++i){
		for(re int j=1;j<=2*n;++j) v[i].push_back(rd);
		sort(v[i].begin(),v[i].end());
	}
	work(1,n,1,k);
	cout<<res<<"\n";
    return ;
}
```
