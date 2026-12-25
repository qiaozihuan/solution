本质不同全局逆序对咋做。

考虑树状数组，再加每种元素的左右界。

现在单点修，考虑会影响什么。

你发现其实也就影响 $O(1)$ 个部分前缀和后缀，这个东西是好处理的。

按照时间来搞的话可以用 cdq 分治做，把修改改成插入删除状物，用 set 简单维护一下，然后直接处理出来每次变化量即可。

由于答案求的是总值，前缀和搞一下就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
set<int>s[100001];
int L[100001];
int R[100001];
int a[100001];
struct Node{
	int tree[100001];
	stack<int>st;
	inline int lowbit(int x){
		return x&(-x);
	}
	inline void add(int p,int x){
		if (!p){
			return;
		}
		st.push(p);
		for (int i=p;i<=n;i+=lowbit(i)){
			tree[i]+=x;
		}
		return;
	}
	inline int ask(int p){
		int res=0;
		for (int i=p;i;i-=lowbit(i)){
			res+=tree[i];
		}
		return res;
	}
	inline void clear(){
		while (st.size()){
			int x=st.top();
			st.pop();
			for (int i=x;i<=n;i+=lowbit(i)){
				tree[i]=0;
			}
		}
		return;
	}
}t;
struct node{
	int x,y;
	int op;
	int k,t;
}e[800001];
int tot;

inline bool cmp(node a,node b){
	return a.x<b.x;
}
inline void add(int x,int y,int op,int k,int t){
	e[++tot].k=k;
	e[tot].op=op;
	e[tot].t=t;
	e[tot].x=x;
	e[tot].y=y;
	return; 
}

inline void change(int x,int t){
	int l,r;
	if (!s[x].size()){
		l=n+1;
		r=0;
	}
	else{
		l=*s[x].begin();
		r=*(--s[x].end());
	}
	if (l!=L[x]){
		add(x,L[x],0,-1,t);
		L[x]=l;
		add(x,L[x],0,1,t);
	}
	if (r!=R[x]){
		add(x,R[x],1,-1,t);
		R[x]=r;
		add(x,R[x],1,1,t);
	}
}

long long sum[100001];
inline void cdq(int l,int r){
	if (l>=r){
		return;
	}
	int mid=(l+r)/2;
	cdq(l,mid);
	cdq(mid+1,r);
	stable_sort(e+l,e+mid+1,cmp);
	stable_sort(e+mid+1,e+r+1,cmp);
	for (int i=r,j=mid;i>=mid+1;i--){
		if (e[i].op){
			while (j>=l && e[j].x>e[i].x){
				if (!e[j].op){
					t.add(e[j].y,e[j].k);
				}
				j--;
			}
			sum[e[i].t]+=e[i].k*t.ask(e[i].y);
		}
	}
	t.clear();
	for (int i=mid+1,j=l;i<=r;i++){
		if (!e[i].op){
			while (j<=mid && e[j].x<e[i].x){
				if (e[j].op){
					t.add(e[j].y,e[j].k);
				}
				j++;
			}
			sum[e[i].t]+=e[i].k*(t.ask(n)-t.ask(e[i].y-1));
		}
		
	}
	t.clear();
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for (int i=1;i<=n;i++){
		cin>>a[i];
		s[a[i]].insert(i);
	}
	for (int i=1;i<=n;i++){
		if (!s[i].size()){
			L[i]=n+1;
			R[i]=0;
		}
		else{
			L[i]=*s[i].begin();
			R[i]=*(--s[i].end());
		}
		add(i,L[i],0,1,0);
		add(i,R[i],1,1,0);
	}
	cin>>m;
	for (int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		if (a[x]==y){
			continue;
		}
		s[a[x]].erase(x);
		change(a[x],i);
		a[x]=y;
		s[a[x]].insert(x);
		change(a[x],i);
	}
	cdq(1,tot);
	for (int i=0;i<=m;i++){
		if (i){
			sum[i]+=sum[i-1];
		}
		cout<<sum[i]<<'\n';
	}
	return 0;
}
```
