[$\text{Link}$](https://www.luogu.com.cn/problem/P11197)。

### $\large \text{Solutoin}$  

三维偏序板子题。  

记 $T_i$ 为 $i$ 在 $T$ 中的位置，$G_{i,j}$ 为 $j$ 在 $P(i)$ 中的位置，答案即为满足 $T_i<T_j$，$G_{1,i}<G_{1,j}$，$G_{2,i}<G_{2,j}$，$G_{3,i}<G_{3,j}$ 或 $T_j<T_i$，$G_{1,j}<G_{1,i}$，$G_{2,j}<G_{2,i}$，$G_{3,j}<G_{3,i}$ 的 $(i,j)$ 的对数。容易发现第一维是没用的，然后 cdq 求解三维偏序即可。  

时间复杂度 $O(n \log^2 n)$。
::::warning[注意]
1. 请使用归并或 `stable_sort` 来排序，优化常数。
2. 答案会很大，请开 `long long`。
::::
::::success[[AC](https://www.luogu.com.cn/record/289420348) Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define sort stable_sort
using namespace std;
const int N=5e5+7;
int n,p[4][N],id[4][N],x,ans=0,tot;
struct node{
	int a,b,c;
}now[N];
struct Fenwick{
	int tr[N];
	inline int lowbit(int x){return x&-x;}
	void add(int x,int k){
		while(x<=n)tr[x]+=k,x+=lowbit(x);
	}
	int query(int x){
		int res=0;
		while(x>0)res+=tr[x],x-=lowbit(x);
		return res;
	}
	void clear(int x){
		while(x<=n)tr[x]=0,x+=lowbit(x);
	}
}bit;
bool cmp(node a,node b){
	if(a.a!=b.a)return a.a<b.a;
	if(a.b!=b.b)return a.b<b.b;
	return a.c<b.c;
}
bool cmp1(node a,node b){
	if(a.b!=b.b)return a.b<b.b;
	return a.c<b.c;
}
void cdq(int l,int r){
	if(l==r)return;
	int mid=l+r>>1;
	cdq(l,mid);cdq(mid+1,r);
	sort(now+l,now+mid+1,cmp1);
	sort(now+mid+1,now+r+1,cmp1);
	int j=mid+1,i=l;
	while(j<=r){
		while(i<=mid&&now[i].b<now[j].b){
			bit.add(now[i].c,1);
			i++;
		}
		ans+=bit.query(now[j].c-1);
		j++;
	}
	for(int k=l;k<i;k++)bit.clear(now[k].c);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>x;
	for(int i=1;i<=3;i++){
		for(int j=1;j<=n;j++)cin>>p[i][j];
	} 
	for(int i=1;i<=3;i++){
		for(int j=1;j<=n;j++)id[i][p[i][j]]=j;
	} 
	for(int i=1;i<=n;i++)
		now[++tot]={id[1][i],id[2][i],id[3][i]};
	sort(now+1,now+tot+1,cmp);
	cdq(1,tot);
	cout<<ans;
}
```
::::
