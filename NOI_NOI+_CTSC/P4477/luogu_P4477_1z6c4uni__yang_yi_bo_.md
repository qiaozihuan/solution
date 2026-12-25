题目实质上时让我们求对于 $b$ 数组的 $[l,r]$ 中挑选出一些数，$a$ 数组中挑选出数量相等的数，两两相加都 $\le z$，求最多可以添加多少个数。

暴力跑匈牙利肯定不可行。

对于一个数 $b_i$ 其能在排序后的 $a$ 能匹配的数构成了 $a$ 的一个前缀。

明显先对 $a$ 排序。

越小的的 $a_i$ 明显越有用，所有 $b_i$ 都去匹配更大的 $a_j$，若 $a_j$ 被占用往前面填。

考虑 $q$ 次询问，离线后将询问区间的公共部分保留，考虑莫队。

莫队的左右指针移动时添加和释放 $b_i$ 时会添加和释放 $a_i$，$a_i$ 可以匹配正在等待的 $b_i$。 

维护 $suma_k$ 表示 $a$ 还有多少空闲的位置，$sumb_k$ 表示 $b$ 匹配的位置在该区间中本可以匹配但是被占用的位置数量，$ans_k$ 管辖范围内的匹配数。

添加 $b_i$ 时，找到最大的 $a_j$ 使得，$b_i+a_j\le z$。

若 $a_j$ 被占用了，则又多了一个被占用的。

若 $a_j$ 没被占用，则少了了一个被空闲的位置，$b_j$ 可以占用这个位置。

释放 $b_i$ 时，找到最大的 $a_j$ 使得，$b_i+a_j\le z$。

若该位置只有一个数想匹配，则之后没有数匹配了，空闲位置多一，答案为 $0$。

若该位置只有多个数想匹配，则等待匹配的数少一。

对于区间的合并，我们计算左右区间的和后，可以把右区间的等待的数都丢到左区间。

最后的查询就是查询根结点了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5;
int n,m,t,q,num;
int a[N],b[N];
struct kkk{
	int l,r,id;
}c[N];
struct kkkk{
	int suma,sumb,ans;
}tree[2000005];
int ans[N];
void pushup(int x){
	int res=min(tree[x*2].suma,tree[x*2+1].sumb);
	tree[x].suma=tree[x*2].suma+tree[x*2+1].suma-res;
	tree[x].sumb=tree[x*2].sumb+tree[x*2+1].sumb-res;
	tree[x].ans=tree[x*2].ans+tree[x*2+1].ans+res;
}
void init(int k,int l,int r){
	if(l==r){
		tree[k].suma=1;
		return;
	}
	int mid=(l+r)>>1;
	init(k*2,l,mid);
	init(k*2+1,mid+1,r);
	pushup(k); 
}
void modify(int k,int l,int r,int pos,int id){
	if(a[l]+b[pos]>num)return;
	if(l==r){
		if(id==1){
			if(tree[k].suma==1){
				tree[k].ans=1,tree[k].suma--;
			}else{
				tree[k].sumb++;
			}
		}else{
			if(tree[k].sumb==0){
				tree[k].suma=1,tree[k].ans=0;
			}else{
				tree[k].sumb--;
			}
		}return;
	}
	int mid=(l+r)>>1;
	if(a[mid+1]+b[pos]>num)modify(k*2,l,mid,pos,id);
	else modify(k*2+1,mid+1,r,pos,id);
	pushup(k);
}
void add(int x){
	modify(1,1,n,x,1);
}
void del(int x){
	modify(1,1,n,x,-1);
}
bool cmp(kkk x,kkk y){
	if(x.l/t==y.l/t){
		if((x.l/t)%2==0)return x.r<y.r;
		return x.r>y.r;
	}return x.l/t<y.l/t;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>num;
	for(int i=1;i<=n;i++)cin>>a[i];
	sort(a+1,a+n+1);
	init(1,1,n);
	for(int i=1;i<=m;i++)cin>>b[i];
	t=sqrt(m);
	cin>>q;
	for(int i=1;i<=q;i++){
		cin>>c[i].l>>c[i].r;
		c[i].id=i;
	}sort(c+1,c+q+1,cmp);
	int x=1,y=0;
	for(int i=1;i<=q;i++){
		int s=c[i].l,t=c[i].r;
		while(x>s){
			add(--x);
		}while(y<t){
			add(++y);
		}while(x<s){
			del(x++);
		}while(y>t){
			del(y--);
		}
		ans[c[i].id]=tree[1].ans;
	}for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
	return 0;
}
```
