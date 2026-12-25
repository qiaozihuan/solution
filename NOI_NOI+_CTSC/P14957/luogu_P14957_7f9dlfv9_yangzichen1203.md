先安利一下 [我的模板库](https://www.luogu.com.cn/article/rctqsqmg)。

由于我只会一层的 cdq 分治，所以我们对第一维离散化，然后第二维 cdq 分治，第三维和第四维用树状数组套线段树维护。

本题要注意的一个点：因为这题原矩阵和询问矩阵是分开的，所以我们另外维护一个标记来记录这个矩阵属于哪一种类型。当矩阵完全相同时，先处理原矩阵，再处理询问矩阵，这样能严格保证正确性。

各种做法用时（最大点）：二维分块（$4.35$），cdq 套 cdq 套树状数组（$4.54$），cdq 套二维线段树（$7.69$），树套树套树、K-D Tree（TLE）。

实现难度：因人而异，我认为还是二维线段树写起来方便。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 800005
int n,m,ans[MAXN];
int cnt=0;
struct Node{
	int a,b,c,d,id;
	bool op;
}a[MAXN];
bool cmp1(Node x,Node y){
	if(x.a!=y.a) return x.a<y.a;
	if(x.b!=y.b) return x.b<y.b;
	if(x.c!=y.c) return x.c<y.c;
	if(x.d!=y.d) return x.d<y.d;
	return x.op<y.op;
}
bool cmp2(Node x,Node y){
	if(x.b!=y.b) return x.b<y.b;
	if(x.c!=y.c) return x.c<y.c;
	if(x.d!=y.d) return x.d<y.d;
	return x.op<y.op;
}
vector<int> v1,v2;
int V1,V2;
class BitSGT{
	private:
		int cnt=0;
		struct Node{
			int ls,rs,sum;
		}tr[MAXN*256];
		int rt[MAXN];
		int newnode(){
			cnt++;
			tr[cnt].ls=tr[cnt].rs=tr[cnt].sum=0;
			return cnt;
		}
		void modify(int &c,int L,int R,int x,int k){
			if(!c) c=newnode();
			tr[c].sum+=k;
			if(L==R) return ;
			int mid=(L+R)/2;
			if(x<=mid) modify(tr[c].ls,L,mid,x,k);
			else modify(tr[c].rs,mid+1,R,x,k);
		}
		int query(int c,int L,int R,int x){
			if(!c) return 0;
			if(L==R) return tr[c].sum;
			int mid=(L+R)/2;
			if(x<=mid) return query(tr[c].ls,L,mid,x);
			else return tr[tr[c].ls].sum+query(tr[c].rs,mid+1,R,x);
		}
	public:
		void add(int x,int y,int k){
			while(x<=V1){
				modify(rt[x],1,V2,y,k);
				x+=x&-x;
			}
		}
		void clear(int x){
			while(x<=V1){
				rt[x]=0;
				x+=x&-x;
			}
			cnt=0;
		}
		int query(int x,int y){
			int ans=0;
			while(x){
				ans+=query(rt[x],1,V2,y);
				x-=x&-x;
			}
			return ans;
		}
}tr;
void cdq(int l,int r){
	if(l==r) return ;
	int mid=(l+r)/2;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(a+l,a+mid+1,cmp2);
	sort(a+mid+1,a+r+1,cmp2);
	int x=l,y=mid+1;
	while(y<=r){
		while(x<=mid&&a[x].b<=a[y].b){
			if(a[x].op==0){
				tr.add(a[x].c,a[x].d,1);
			}
			x++;
		}
		if(a[y].op==1){
			ans[a[y].id]+=tr.query(a[y].c,a[y].d);
		}
		y++;
	}
	For(i,l,x-1){
		tr.clear(a[i].c);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	For(i,1,n){
		cnt++;
		cin>>a[cnt].a>>a[cnt].b>>a[cnt].c>>a[cnt].d;
		a[cnt].op=0;
		a[cnt].id=-1;
	}
	For(i,1,m){
		cnt++;
		cin>>a[cnt].a>>a[cnt].b>>a[cnt].c>>a[cnt].d;
		a[cnt].op=1;
		a[cnt].id=i;
	}
	For(i,1,cnt){
		a[i].c=-a[i].c;
		a[i].d=-a[i].d;
		v1.push_back(a[i].c);
		v2.push_back(a[i].d);
	}
	sort(v1.begin(),v1.end());
	v1.erase(unique(v1.begin(),v1.end()),v1.end());
	V1=v1.size();
	sort(v2.begin(),v2.end());
	v2.erase(unique(v2.begin(),v2.end()),v2.end());
	V2=v2.size();
	For(i,1,cnt){
		a[i].c=lower_bound(v1.begin(),v1.end(),a[i].c)-v1.begin()+1;
		a[i].d=lower_bound(v2.begin(),v2.end(),a[i].d)-v2.begin()+1;
	}
	sort(a+1,a+cnt+1,cmp1);
	cdq(1,cnt);
	For(i,1,m){
		cout<<ans[i]<<'\n';
	}
	return 0;
}
```
:::
