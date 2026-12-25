[题面](https://www.luogu.com.cn/problem/P6325)

感觉很水，随便交了一发就是最优解。

首先观察到 $A,B$ 的范围比较大，可以先离散化出来。

考虑值域分块。

将所有学生按 $B$ 的值分成 $\sqrt{n}$ 个块。

对于一个询问 $i$，我们可以从第 $i$ 个学生所在的块 $p$ 开始，依次枚举所有块，这样保证了找出的学生的 $B$ 值合法且最小。

若找到一个块中存在学生的 $A$ 值合法，则枚举这个块中的所有学生，找到最优的就行了。

不存在这样的块则必定不存在合法的学生，输出 ``NE`` 即可。

而如何判断一个块中存在 $A$ 值合法的学生呢？

我们可以记录下来当前时间节点，这个块 $t$ 中 $A$ 值最大的学生的 $A$ 值，记为 $mxA_t$。

则我们只需要找到最小的 $t$ 使得 $t\geq p$ 且 $mxA_t\geq A_i$。

时间是 $O(n\sqrt{n})$ 的。

代码：

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
int n;
struct Student{
	int A,B;
} st[N];
int cnt;
int h[N],tot;
struct Query{
	int id,t;
} q[N];
int num;
int block,bl[N],mx;
vector <int> alv[450];
int mxA[450];
inline int Getans(int k,int id){
	int res(0);
	for(int i(0);i<alv[k].size();++i){
		int cur(alv[k][i]);
		if(cur==id) continue;
		if(st[cur].A<st[id].A||st[cur].B<st[id].B) continue;
		if(res){
			if(st[cur].B<st[res].B) res=cur;
			else if(st[cur].B==st[res].B&&st[cur].A<st[res].A) res=cur;
		}
		else res=cur;
	}
	return res;
}
inline int Solve(int id){
	if(alv[bl[id]].size()>1){//如果想和询问的学生在同一块，这个块中至少要由两个人
		int res(Getans(bl[id],id));
		if(res) return res;
	}
	for(int i(bl[id]+1);i<=mx;++i)
		if(alv[i].size()&&mxA[i]>=st[id].A)
			return Getans(i,id);
	return 0;
}
int main(){
	scanf("%d",&n);
	for(int i(1);i<=n;++i){
		char op;scanf(" %c",&op);
		if(op=='D'){
			++cnt;
			scanf("%d%d",&st[cnt].A,&st[cnt].B);
			h[++tot]=st[cnt].B;
		}
		else{
			++num;
			scanf("%d",&q[num].id);
			q[num].t=cnt;
		}
	}
	sort(h+1,h+1+tot);tot=unique(h+1,h+1+tot)-h-1;block=sqrt(tot);
	for(int i(1);i<=cnt;++i){
		st[i].B=lower_bound(h+1,h+1+tot,st[i].B)-h;
		mx=max(mx,bl[i]=(st[i].B-1)/block+1);
	}//离散化
	for(int i(1),j(1);i<=cnt&&j<=num;++i){
		alv[bl[i]].push_back(i);
		mxA[bl[i]]=max(mxA[bl[i]],st[i].A);
		while(q[j].t==i){
			int ans(Solve(q[j].id));
			if(ans) printf("%d\n",ans);
			else puts("NE");
			++j;
		}
	}
	return 0;
}
```
