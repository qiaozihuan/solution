考虑维护每个值所对应的位置。为了简化思考，本题解直接使用平衡树维护。

假设最后一个数字是非负数。那么我们在操作时直接把负数设为最大值，对应在平衡树上就是插到平衡树右侧；把非负数设为最小值，对应在平衡树上就是插到平衡树左侧。由于最后一个数的存在，显然图是连通的。

我们把最后一段负数单独拉出来考虑。很显然令其直接取最大值会导致图不连通。那么我们“委曲求全”找出最大的一个负数，把它插到最右边一个元素的左侧（反映到排列上就是把这个位置设为比最大值小一点的值），并把前面的点全都插到右侧（设为最大值）。然后再找下一个最小的元素，以此类推。实现上可以通过寻找后缀最大值找到这些需要操作的点。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define PLL pair<int,int>
#define U6 unsigned long long
#define f first
#define s second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
using namespace std;void solve(signed F);void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=1;M?(cin>>t,0):t=1;while(t--)solve(t);return 0;}
#define int long long
const int inf=1e18,N_=100050,mod=998244353,P=1e9+7,N=1e6+50,N2=5050;
void init(){}
int a[N],p[N],n;
struct node{
	int l,r,v,k,s;
}t[N];
int tot,m,root;
int newnode(int v){
	t[++tot].v=v;
	t[tot].k=rand();
	t[tot].s=1;
	t[tot].l=t[tot].r=0;
	return tot;
}
void pushup(int x){
	t[x].s=t[t[x].l].s+t[t[x].r].s+1;
}
void split(int p,int v,int&x,int&y){
	if(!p){x=y=0;return;}
	if(t[t[p].l].s+1<=v){
		x=p;
		split(t[p].r,v-t[t[p].l].s-1,t[p].r,y);
	}else{
		y=p;
		split(t[p].l,v,x,t[p].l);
	}
	pushup(p);
}
int merge(int x,int y){
	if(!x||!y)return x+y;
	if(t[x].k<t[y].k)t[x].r=merge(t[x].r,y),pushup(x),y=0;
	else t[y].l=merge(x,t[y].l),pushup(y),x=0;
	return x+y;
}
vector<int>v;
void search(int x){
	if(x==0)return;
	search(t[x].l);
	v.pb(t[x].v);
	search(t[x].r);
}
int subsolve(int x){
	int root2=0,mx=-inf,ans=0;
	vector<int>v;
	for(int i=n;i>=x;i--){
		if(a[i]>mx)v.pb(i),mx=a[i];
	}	
	reverse(v.begin(),v.end());
	for(int i=0;i<v.size();i++){
		int t2,y=newnode(v[i]),z;
		if(root){
			split(root,t[root].s-1,t2,z);
			root=merge(merge(t2,y),z);
			ans+=a[v[i]];
		}else root=y; 
		for(int j=((i==0)?x:(v[i-1]+1));j<v[i];j++){
			root=merge(root,newnode(j));
			ans+=a[v[i]];
		}
	}
	return ans;
}
void solve(signed F){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	int t=n;
	while(a[t]<0)t--;
	t++;
	int ans=0;
	tot=root=0;
	for(int i=1;i<t;i++){
		if(a[i]>=0){
			ans+=(i-1)*a[i];
			root=merge(newnode(i),root);
		}else{
			root=merge(root,newnode(i));
		}
	}
	ans+=subsolve(t);
	v.clear();
	search(root);
	for(int i=0;i<v.size();i++){
		p[v[i]]=i+1;
	}	
	for(int i=1;i<=n;i++)cout<<p[i]<<" ",assert(p[i]<=n),assert(p[i]>=1);

}
```
::::
