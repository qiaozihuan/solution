## 思路

先从最暴力的方法入手，建立队列，一个一个进行查找，但这样的时间显然是无法通过本题的。

我们可以尝试通过分块的思想来优化暴力，也就是“大局维护，局部朴素”的思想。

我们先以每块磁石的**质量**来进行排序，用**排序后**的序列进行分块，随后对于每一块内按照**离原点的距离**进行排序。注意：这里的距离指的是**直线距离**，要用勾股定理求。

我们同样使用一个**队列**来记录已经被收入的磁石，每次使用队首磁石来吸引剩余磁石。

## CODE

```c++
#include<bits/stdc++.h>
using namespace std;
struct node{
	int x,y,m,p,r;
	double jl;
}Arr[250010],Brr[250010];
bool cmp(node a,node b){
	return a.m<b.m;
}
bool Cmp(node a,node b){
	return a.jl<b.jl;
}
struct node1{
	int p,r;
};
int l[10010],r[10010];
bool flag[250010];
main(){
	int X,Y,P,R,n;
	cin>>X>>Y>>P>>R>>n;
	for(int i=1;i<=n;i++){
		cin>>Arr[i].x>>Arr[i].y>>Arr[i].m>>Arr[i].p>>Arr[i].r;
		Arr[i].jl=sqrt(1.00*(Arr[i].x-X)*(Arr[i].x-X)+1.00*(Arr[i].y-Y)*(Arr[i].y-Y));//勾股求距离
		Brr[i]={Arr[i].x,Arr[i].y,Arr[i].m,Arr[i].p,Arr[i].r,Arr[i].jl};
	}
	sort(Arr+1,Arr+n+1,cmp);//先以质量为基准
	sort(Brr+1,Brr+n+1,cmp);
	int tot=0,L=1,Rr=0,SQRT=sqrt(n);
	for(;L<=n;L=Rr+1){
		tot++;
		Rr=min(tot*SQRT,n);
		l[tot]=L;
		r[tot]=Rr;
		sort(Arr+L,Arr+Rr+1,Cmp);//再以距离为基准
	}
	queue<node1> que;
	que.push({P,R});
	int cnt=0;
	while(!que.empty()){
		auto Now=que.front();//取出队首
		que.pop();
		int ID=1;
		while(ID<=tot){
			if(Brr[r[ID]].m>Now.p) break;
			ID++;
		}
		for(int i=1;i<ID;i++){
			while(l[i]<=r[i]){
				if(flag[l[i]]){
					l[i]++;
					continue;
				}
				if(Arr[l[i]].jl<=Now.r){
					flag[l[i]]=true;
					que.push({Arr[l[i]].p,Arr[l[i]].r});
					cnt++;
					l[i]++;
				}
				else break;
			}
		}
		if(ID>tot) continue;
		for(int i=l[ID];i<=r[ID];i++){
			if(flag[i]) continue;
			if(Arr[i].jl<=Now.r&&Arr[i].m<=Now.p){
				flag[i]=true;
				que.push({Arr[i].p,Arr[i].r});
				cnt++;
			}
		}
	}
	cout<<cnt;
}
```
