这道题非常好的锻炼了代码能力和调试能力，给我写得有一点四了。

## 题意
给定一张 $2 \times n$ 的网格图，每个点初始向相邻点连边，动态删加边，问桥数。

## 思路
我们先观察网格图，若两列存在竖边，且它们之间的两条水平边都存在，那么构成一个环，环及其内部的竖边上无桥。\
桥只存在于开头、结尾以及两个环中间。

我们去维护非桥边。\
设环内竖边列数为 $cnt$，最左竖边列为 $mn$，最右为 $mx$，则该环贡献的非桥边数为 $2(mx - mn) + cnt$。

我们考虑线段树，维护：\
$mx,mn,cnt,sum,f$：中间的最左、最右竖边的位置、竖边数、非桥边数，该段最右列是否双连通。\
$llen,lmn,lmx,lcnt$：左边界的双连通的列间数、最左、最右竖边的位置、竖边数。\
$rlen,rmn,rmx,rcnt$：右边界的双连通的列间数、最左、最右竖边的位置、竖边数。

然后合并叶子结点。\
若左子节点的 $llen$ 等于其区间长度且左子节点的 $f$ 为真，则左右边界块可以合并，右边界同理。\
考虑如何计算 $sum$：
- 若边界列间不是双连通，则 $sum$ 等于左右子节点的 $sum$ 之和再加上左右子节点各自的边界块贡献。
- 若边界列间是双连通，且左右子节点的边界块都不是整个子节点，则 $sum$ 等于左右子节点的 $sum$ 之和再加上左节点的右边界与右节点的左边界合并后的贡献。

有点难写，粘个代码。
:::info[push_up]
```cpp
void push_up(int v,int l,int r){//合并 
	int mid=(l+r)>>1;
	tr[v].mn=min(tr[v*2].mn,tr[v*2+1].mn);
	tr[v].mx=max(tr[v*2].mx,tr[v*2+1].mx);
	tr[v].cnt=tr[v*2].cnt+tr[v*2+1].cnt;
	tr[v].f=tr[v*2+1].f;
	
	if(tr[v*2].llen==mid-l&&tr[v*2].f){//左边界 
		tr[v].llen=tr[v*2].llen+tr[v*2+1].llen+1;
		tr[v].lmn=min(tr[v*2].mn,tr[v*2+1].lmn);
		tr[v].lmx=max(tr[v*2].mx,tr[v*2+1].lmx);
		tr[v].lcnt=tr[v*2].cnt+tr[v*2+1].lcnt;
	}else{
		tr[v].llen=tr[v*2].llen;
		tr[v].lmn=tr[v*2].lmn;
		tr[v].lmx=tr[v*2].lmx;
		tr[v].lcnt=tr[v*2].lcnt;
	}
	
	if(tr[v*2+1].rlen==r-mid-1&&tr[v*2].f){//右边界 
		tr[v].rlen=tr[v*2].rlen+tr[v*2+1].rlen+1;
		tr[v].rmn=min(tr[v*2+1].mn,tr[v*2].rmn);
		tr[v].rmx=max(tr[v*2+1].mx,tr[v*2].rmx);
		tr[v].rcnt=tr[v*2].rcnt+tr[v*2+1].cnt;
	}else{
		tr[v].rlen=tr[v*2+1].rlen;
		tr[v].rmn=tr[v*2+1].rmn;
		tr[v].rmx=tr[v*2+1].rmx;
		tr[v].rcnt=tr[v*2+1].rcnt;
	}
	
	tr[v].sum=tr[v*2].sum+tr[v*2+1].sum;//算sum 
	if(tr[v*2].f==0){
		if(tr[v*2].rlen!=mid-l) 
			tr[v].sum+=ask(tr[v*2].rmn,tr[v*2].rmx,tr[v*2].rcnt);
		if(tr[v*2+1].llen!=r-mid-1) 
			tr[v].sum+=ask(tr[v*2+1].lmn,tr[v*2+1].lmx,tr[v*2+1].lcnt);
	}else{
		if(tr[v*2].rlen!=mid-l&&tr[v*2+1].llen!=r-mid-1)
tr[v].sum+=ask(min(tr[v*2].rmn,tr[v*2+1].lmn),max(tr[v*2].rmx,tr[v*2+1].lmx),tr[v*2].rcnt+tr[v*2+1].lcnt);
	}
}
```
:::

修改和查询函数比较简单，就不展开讲了，直接看代码吧。\
时间复杂度 $O(n \log n)$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5;
const int inf=1e9;
int T,n,q,xa[N],xb[N],y[N],z;

struct node{
	int mn,mx,cnt,sum,f;//中间的最左、最右竖边的位置、竖边数、非桥边数，该段最右列是否双连通
	int llen,lmn,lmx,lcnt;//左边界的双连通的列间数、最左、最右竖边的位置、竖边数
	int rlen,rmn,rmx,rcnt;//右边界的双连通的列间数、最左、最右竖边的位置、竖边数
};

struct tree{
	node tr[N<<2];
	
	int ask(int mn,int mx,int cnt){//算贡献 
		if(cnt<2||mn>mx) return 0;
		return 2*(mx-mn)+cnt;
	}
	
	void push_up(int v,int l,int r){//合并 
		int mid=(l+r)>>1;
		tr[v].mn=min(tr[v*2].mn,tr[v*2+1].mn);
		tr[v].mx=max(tr[v*2].mx,tr[v*2+1].mx);
		tr[v].cnt=tr[v*2].cnt+tr[v*2+1].cnt;
		tr[v].f=tr[v*2+1].f;
		
		if(tr[v*2].llen==mid-l&&tr[v*2].f){//左边界 
			tr[v].llen=tr[v*2].llen+tr[v*2+1].llen+1;
			tr[v].lmn=min(tr[v*2].mn,tr[v*2+1].lmn);
			tr[v].lmx=max(tr[v*2].mx,tr[v*2+1].lmx);
			tr[v].lcnt=tr[v*2].cnt+tr[v*2+1].lcnt;
		}else{
			tr[v].llen=tr[v*2].llen;
			tr[v].lmn=tr[v*2].lmn;
			tr[v].lmx=tr[v*2].lmx;
			tr[v].lcnt=tr[v*2].lcnt;
		}
		
		if(tr[v*2+1].rlen==r-mid-1&&tr[v*2].f){//右边界 
			tr[v].rlen=tr[v*2].rlen+tr[v*2+1].rlen+1;
			tr[v].rmn=min(tr[v*2+1].mn,tr[v*2].rmn);
			tr[v].rmx=max(tr[v*2+1].mx,tr[v*2].rmx);
			tr[v].rcnt=tr[v*2].rcnt+tr[v*2+1].cnt;
		}else{
			tr[v].rlen=tr[v*2+1].rlen;
			tr[v].rmn=tr[v*2+1].rmn;
			tr[v].rmx=tr[v*2+1].rmx;
			tr[v].rcnt=tr[v*2+1].rcnt;
		}
		
		tr[v].sum=tr[v*2].sum+tr[v*2+1].sum;//算sum 
		if(tr[v*2].f==0){
			if(tr[v*2].rlen!=mid-l) 
				tr[v].sum+=ask(tr[v*2].rmn,tr[v*2].rmx,tr[v*2].rcnt);
			if(tr[v*2+1].llen!=r-mid-1) 
				tr[v].sum+=ask(tr[v*2+1].lmn,tr[v*2+1].lmx,tr[v*2+1].lcnt);
		}else{
			if(tr[v*2].rlen!=mid-l&&tr[v*2+1].llen!=r-mid-1)
tr[v].sum+=ask(min(tr[v*2].rmn,tr[v*2+1].lmn),max(tr[v*2].rmx,tr[v*2+1].lmx),tr[v*2].rcnt+tr[v*2+1].lcnt);
		}
	}
	
	void build(int v,int l,int r){//建树 
		if(l==r){
			tr[v]={(y[l]?l:inf),(y[l]?l:-inf),y[l],0,(xa[l]&&xb[l]),
					0,(y[l]?l:inf),(y[l]?l:-inf),y[l],
					0,(y[l]?l:inf),(y[l]?l:-inf),y[l]};
			return;
		}
		
		int mid=(l+r)>>1;
		build(v*2,l,mid);build(v*2+1,mid+1,r);
		push_up(v,l,r);
	}
	
	void updata(int v,int l,int r,int x){//改竖边 
		if(l>x||x>r) return;
		
		if(l==r){
			tr[v].mn=tr[v].lmn=tr[v].rmn=(y[x]?x:inf);
			tr[v].mx=tr[v].lmx=tr[v].rmx=(y[x]?x:-inf);
			tr[v].cnt=tr[v].lcnt=tr[v].rcnt=y[x];
			return;
		}
		
		int mid=(l+r)>>1;
		updata(v*2,l,mid,x);updata(v*2+1,mid+1,r,x);
		push_up(v,l,r);
	}
	
	void change(int v,int l,int r,int x){//改水平边 
		if(l>x||x>r) return;
		
		if(l==r){tr[v].f=(xa[x]&&xb[x]);return;}
		
		int mid=(l+r)>>1;
		change(v*2,l,mid,x);change(v*2+1,mid+1,r,x);
		push_up(v,l,r);
	}
	
	int query(){//查询 
		if(tr[1].llen+tr[1].rlen>=n-1) return ask(tr[1].mn,tr[1].mx,tr[1].cnt);//若整个图是一个环，直接返回答案 
		
		int res=tr[1].sum;//否则答案是中间的sum加上左右边界的贡献 
		if(tr[1].llen>0) res+=ask(tr[1].lmn,tr[1].lmx,tr[1].lcnt);
		if(tr[1].rlen>0) res+=ask(tr[1].rmn,tr[1].rmx,tr[1].rcnt);
		return res;
	}
	
}seg;
signed main(){
	
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> T;
	while(T--){
		
		cin >> n >> q;
		z=3*n-2;
		for(int i=1;i<n;i++) xa[i]=xb[i]=1;
		for(int i=1;i<=n;i++) y[i]=1;
		seg.build(1,1,n);
		
		while(q--){
			int op,a1,a2,b1,b2;
			cin >> op >> a1 >> b1 >> a2 >> b2;
			
			if(b1==b2){
				
				y[b1]=(op==1);
				seg.updata(1,1,n,b1);//改竖边 
				
			}else{
				
				if(a1==0) xa[min(b1,b2)]=(op==1);
				else xb[min(b1,b2)]=(op==1);
				
				seg.change(1,1,n,min(b1,b2));//改水平边 
				
			}
			
			z+=(op==1?1:-1);
			
			cout << z-seg.query() << '\n';
		}
	}
	return 0;
}
```

:::
