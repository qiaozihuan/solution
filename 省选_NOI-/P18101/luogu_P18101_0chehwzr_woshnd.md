### 思路
由于操作仅为前缀 $[1, x]$ 或后缀 $[x, n]$ 覆盖，纸带上的颜色段始终保持连续排列。

用双端队列维护当前纸带从左至右的颜色段序列。

- 前缀操作：从队首弹出被覆盖段，处理首部截断，压入新段。
- 后缀操作：从队尾弹出被覆盖段，处理尾部截断，压入新段。
  
用权值树状数组维护当前可见颜色集合。当某颜色段完全消失时 $-1$，新颜色出现时 $+1$。


将询问按右端点 $r$ 排序，依次执行操作 $1 \to m$，对于询问 $[l, r]$，答案即为树状数组中区间 $[l, r]$ 的和。

### 代码
```cpp
#include<bits/stdc++.h>
#define lowbit(x) (x&(-x))
using namespace std;
const int N=5e5+5;
int o[N],x[N],tr[N],ans[N];
int n,m,Q;
struct Node{
	int l,r,id;
	bool operator<(const Node&t)const{
		return r<t.r;
	}
}a[N];
void add(int x,int v){
	for(;x<=m;x+=lowbit(x))tr[x]+=v;
}
int query(int x){
	int ans=0;
	for(;x;x-=lowbit(x))ans+=tr[x];
	return ans;
}
int main(){
	cin>>n>>m>>Q;
	for(int i=1;i<=m;i++)cin>>o[i]>>x[i];
	for(int i=1;i<=Q;i++){
		cin>>a[i].l>>a[i].r;
		a[i].id=i;
	}
	sort(a+1,a+Q+1);
	deque<Node>q;
	int cnt=0;
	for(int i=1;i<=m;i++){
		if(o[i]==0){
		    while(!q.empty()){
		        Node k=q.front();
		        q.pop_front();
		        if(k.r>x[i]) {
		            if(k.l<=x[i])k.l=x[i]+1;
		            q.push_front(k);
		            break;
		        } 
				else add(k.id, -1);
		    }
		    q.push_front({1,x[i],i}); 
		} 
		else{
		    while(!q.empty()){
		        Node k=q.back();
		        q.pop_back();
		        if(k.l<x[i]){
		            if(k.r>=x[i]) k.r=x[i]-1;
		            q.push_back(k);
		            break;
		        } 
				else add(k.id,-1);
		    }
		    q.push_back({x[i],n,i}); 
		}
		add(i,1);
		while(cnt<Q&&a[cnt+1].r==i){
			cnt++;
			ans[a[cnt].id]=query(i);
			if(a[cnt].l>1)ans[a[cnt].id]-=query(a[cnt].l-1);
		}
	}
	for(int i=1;i<=Q;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
