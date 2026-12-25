# 题解：P11987 [JOIST 2025] 集邮比赛 4 / Collecting Stamps 4

## 思路

先单独考虑一个 $(1,1,2,2,\dots,n,n)$ 的排列，交换它的相邻项对 $(x,y)$ 的种类有什么影响。

对于两个互不相同的数 $x,y$，显然 $\{(x,y),(y,x)\}$ 中至少有一个会出现，所以我们考虑 $x,y$ 以什么顺序排布的情况下会只出现一种情况。显然当 $\dots x\dots x \dots y \dots y\dots$ 或 $\dots y\dots y \dots x \dots x\dots$ 时，只会出现 $\{(x,y),(y,x)\}$ 中的一个。我们考虑将每个数的靠前的点看成左括号，靠后的点看成右括号，那么当 $\{(x,y),(y,x)\}$ 中只出现一个时，$x,y$ 的括号分布一定为 $\dots(\dots)\dots(\dots)\dots$，否则一定为 $\dots(\dots(\dots)\dots)\dots$。所以将数看成左右括号后，每有一个 $\dots)\dots(\dots$，就一定会有一个没有出现的 $(x,y)$，而且在 $(x,y)$ 对数 $<n^2$ 之前，即括号序列变成 $((\dots()\dots))$ 之前，一定存在相邻的 $)($，所以每次操作都能使 $(x,y)$ 对数加一，问题变为统计 $\dots)\dots(\dots$ 的数量，设第 $i$ 个起始点的 $\dots)\dots(\dots$ 的数量为 $p_i$。

首先对于 $N\le5000$，我们可以每次直接暴力判断以每个位置起始的路径有有多少个没出现的 $(x,y)$，然后询问就暴力枚举每个起始点，计算代价即可，时间复杂度 $O((n+q)n)$。

## $O((n+q)n)$ 代码
```cpp
cin>>n>>X;n<<=1;
for(int i=1;i<=n;i++){
    cin>>a[i];
    a[i+n]=a[i];
}
for(int i=1;i<=n;i++)cin>>c[i];
ll now=0;
for(int st=1;st<=n;st++){
    ll sum=0;//')'数量
    for(int i=1;i<=n/2;i++)cnt[i]=0;//清空统计数组
    for(int i=st;i<=st+n-1;i++){
        if(cnt[a[i]])sum++;//是')'
        else p[st]+=sum;//是'('
        cnt[a[i]]++;
    }
}
cin>>q;
while(q--){
    ll k;
    cin>>k;
    ll ans=0x3f3f3f3f3f3f3f3f; 
    for(int i=1;i<=n;i++){//枚举每个起始点
        ans=min(ans,c[i]+max(k-(n*n/4-p[i])/*即至少还需要几次修改*/,0ll)*X);//计算代价，这里已经将原本的n乘二了
    }
    cout<<ans<<'\n';
}
```

先考虑加速计算每个起始点的 $p_i$，考虑滑动窗口的思想，每次将窗口往右移，即将最左边移到最右边，那么设和这个点值相同的，原本作为右括号的点设为 $np$，此时 $np$ 成为了左括号，要减去原本右括号的贡献（即 $np$ 右边左括号的数量），加上现在左括号的贡献（即 $np$ 左边右括号的数量），用线段树维护每个点是左括号还是右括号即可，时间复杂度 $O(n \log n)$。

## $O(n \log n)$ 计算每个起始点 $p_i$ 
```cpp
for(int i=1;i<n*2;i++){
    if(i>n){//要将最左边的点移到最右边
        change(1,1,n*2,i-n,0);//减去原本的最左边的点（0为空，1为'('，2为')'）
        p1[a[i]]=p2[a[i]];p2[a[i]]=i;//交换a[i]两个数的左右顺序（因为当前点从i-n移到i，先后顺序肯定变化）
        int np=p1[a[i]];//和a[i]值相同的点
        change(1,1,n*2,np,1);//修改np和i在线段树上的左右顺序
        change(1,1,n*2,i,2);
        now-=find1(1,1,n*2,np+1,i);//修改np的贡献，查找后面左括号的数量
        now+=find2(1,1,n*2,i-n+1,np-1);//查找前面右括号的数量
    }
    else{//插入新的点
        if(!p1[a[i]]){//当前点为'('
            change(1,1,n*2,i,1);
            p1[a[i]]=i;
            now+=find2(1,1,n*2,1,i-1);//查找前面右括号的数量
        }
        else{//当前点为')'
            change(1,1,n*2,i,2);
            p2[a[i]]=i;
        }
    }
    if(i>=n){
        p[i-n+1]=now;//记录答案
    }
}
```

考虑如何加速查询，注意计算每个起始点代价的式子： $c_i+\max(p_i+k-n^2,0)\times X$，由于每次查询时 $k-n^2$ 时固定的，考虑将每个起始点按 $p_i$ 升序排序，那么每次查询对于 $p_i<k-n^2$ 的起始点代价就是 $c_i$。

当 $p_i\ge k-n^2$ 时，代价为 $c_i+(p_i+k-n^2)\times X$，由于 $k-n^2$ 时固定的，所以我们要求最小的 $c_i+p_i\times X$。

每次查询，二分查找第一个 $p_i\ge k-n^2$ 的 $i$，然后统计一下 $c_i$ 的前缀最小值，$c_i+p_i\times X$ 的后缀最小值，在两者中取较小的即可，时间复杂度 $O(q \log n)$。

## 代码

```cpp
ll n,X,q,a[2000010],p1[500010],p2[500010];
ll p[1000010],c[1000010];
struct N{
	int c1,c2;
}tr[8000010];
void pushup(int p){
	tr[p].c1=tr[lc(p)].c1+tr[rc(p)].c1;
	tr[p].c2=tr[lc(p)].c2+tr[rc(p)].c2;
}
void change(int p,int l,int r,int x,int v){
	if(l==r){
		tr[p].c1=(v==1);tr[p].c2=(v==2);
		return ;
	}
	int mid=(l+r)>>1;
	if(x<=mid)change(lc(p),l,mid,x,v);
	else change(rc(p),mid+1,r,x,v);
	pushup(p);
}
int find1(int p,int l,int r,int x,int y){
	if(x>y)return 0;
	if(l>=x&&r<=y)return tr[p].c1;
	int mid=(l+r)>>1,ans=0;
	if(x<=mid)ans+=find1(lc(p),l,mid,x,y);
	if(y>mid)ans+=find1(rc(p),mid+1,r,x,y);
	return ans;
}
int find2(int p,int l,int r,int x,int y){
	if(x>y)return 0;
	if(l>=x&&r<=y)return tr[p].c2;
	int mid=(l+r)>>1,ans=0;
	if(x<=mid)ans+=find2(lc(p),l,mid,x,y);
	if(y>mid)ans+=find2(rc(p),mid+1,r,x,y);
	return ans;
}
struct Q{
	ll v,c;
}b[1000010];
bool cmp(Q a,Q b){
	return a.v<b.v;
}
ll pmn[1000010],smn[1000010];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>X;n<<=1;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		a[i+n]=a[i];
	}
	for(int i=1;i<=n;i++)cin>>c[i];
	ll now=0;
	for(int i=1;i<n*2;i++){
		if(i>n){
			change(1,1,n*2,i-n,0);
			p1[a[i]]=p2[a[i]];p2[a[i]]=i;
			int np=p1[a[i]];
			change(1,1,n*2,np,1);
			change(1,1,n*2,i,2);
			now-=find1(1,1,n*2,np+1,i);
			now+=find2(1,1,n*2,i-n+1,np-1);
		}
		else{
			if(!p1[a[i]]){
				change(1,1,n*2,i,1);
				p1[a[i]]=i;
				now+=find2(1,1,n*2,1,i-1);
			}
			else{
				change(1,1,n*2,i,2);
				p2[a[i]]=i;
			}
		}
		if(i>=n){
			p[i-n+1]=now;
			b[i-n+1]={now,c[i-n+1]};//记录p[i]和c[i] 
		}
		
	}
	sort(b+1,b+1+n,cmp);//按p[i]升序排序 
	pmn[0]=2e18;
	for(int i=1;i<=n;i++)pmn[i]=min(pmn[i-1],b[i].c);//预处理c[i]前缀最小值 
	smn[n+1]=2e18;
	for(int i=n;i;i--)smn[i]=min(smn[i+1],b[i].v*X+b[i].c);//预处理c[i]+p[i]*X后缀最小值 
	smn[0]=smn[1];
	cin>>q;
	while(q--){
		ll k;
		cin>>k;
		int l=0,r=n+1;
		while(l<r){
			int mid=(l+r)>>1;
			if(b[mid].v>=n*n/4-k)r=mid;//二分查找第一个p[i]>=k-n^2的i
			else l=mid+1;
		}
		ll ans=min((r?pmn[r-1]:0x3f3f3f3f3f3f3f3f),smn[r]+(k-n*n/4)*X);//取两者较小值 
		cout<<ans<<'\n';
	}
	return 0;
}

```
