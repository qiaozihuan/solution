首先发现一个颜色 $i$ 最后至少出现一次当且仅当存在一个格子，$[l,r]$ 中最后一个染它的颜色为 $i$。

考虑对于一个询问 $[l,r]$ 倒着做，假设现在加入了 $[i+1,r]$，令集合 $U$ 为 $[i+1,r]$ 所有范围的并集，如果第 $i$ 个修改的范围与 $U$ 的补集有交，那么颜色 $i$ 操作完后一定存在。显然 $U$ 的补集为一段连续的区间，证明：
+ 设 $S_l=\max\limits_{j\in[i+1,r],c_j=0}x_j$，$S_r=\min\limits_{j\in[i+1,r],c_j=1}x_j$，那么 $U=S_l \cup S_r$。
+ 显然如果 $S_l \cap S_r=\varnothing$，那么 $U$ 的补集为一段连续区间。

设 $\operatorname{f}(i)=S_l-S_r-2$，显然 $\operatorname{f}(i)$ 具有单调性，所以我们可以二分出最小的 $i$ 使得 $\operatorname{f}(i)>0$，设二分出的值为 $x$，如果 $i\le x,i\in [l,r]$，那么 $i$ 一定不可见。另外 $S_l$ 和 $S_r$ 可以用ST表维护。

继续分析大于等于 $x$ 的 $i$。
+ 对于 $c_i=0$ 的 $i$，如果 $j\in[i+1,r]$ 中不存在 $x_j\ge x_i$，那么 $i$ 满足条件。
+ 对于 $c_i=1$ 的 $i$，如果 $j\in[i+1,r]$ 中不存在 $x_j\le x_i$，那么 $i$ 满足条件。

则区间 $[l,r]$ 的答案为上面两种情况满足条件的 $i$ 的个数之和。将区间按照 $r$ 排序，用树状数组和单调栈维护是简单的。

总时间复杂度为 $O((m+q)\log m)$。

code：
```cpp
#include<bits/stdc++.h>
#define inl inline
const int N=5e5+10;
using namespace std;
int n,m,q;
int x[N],st[N][23],st2[N][23],p[23],ans[N],sum1[N],sum2[N];
bool op[N];
struct node{
	int l,r,b,it;
}ask[N];
bool cmp(node a,node b){
	return a.r<b.r;
}
inl void init(){
	p[0]=1;for(int i=1;i<=21;i++)p[i]=p[i-1]*2;
	for(int i=1;i<=m;i++){
		sum1[i]=sum1[i-1]+(op[i]==0);
		sum2[i]=sum2[i-1]+(op[i]==1);
		st[i][0]=(op[i]==0)?x[i]:0;
		st2[i][0]=(op[i]==1)?x[i]:n+1;
	}
	for(int t=1;t<=21;t++){
		for(int i=1;i+p[t]-1<=m;i++){
			st[i][t]=max(st[i][t-1],st[i+p[t-1]][t-1]);
			st2[i][t]=min(st2[i][t-1],st2[i+p[t-1]][t-1]);
		}
	}
}
inl int query1(int l,int r){
	if(l>r) return 0;
	int num=log2(r-l+1);
	return max(st[l][num],st[r-p[num]+1][num]);
}
inl int query2(int l,int r){
	if(l>r) return n+1;
	int num=log2(r-l+1);
	return min(st2[l][num],st2[r-p[num]+1][num]);
}
struct BIT{
    int tree[N];
    inl int lowbit(int x){return x&-x;}
    inl void update(int x,int val){
        while(x<=m){
            tree[x]+=val;
            x+=lowbit(x);
        }
    }
    inl int query(int x){
        int res=0;
        while(x){
            res+=tree[x];
            x-=lowbit(x);
        }
        return res;
    }
}bit,bit2;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		cin>>op[i]>>x[i];
	}
	init();
	for(int i=1;i<=q;i++){
		cin>>ask[i].l>>ask[i].r;ask[i].it=i;
		int l=ask[i].l,r=ask[i].r,res=ask[i].r;
		while(l<=r){
			int mid=(l+r)/2;
			if(query2(mid+1,ask[i].r)-query1(mid+1,ask[i].r)>=2){
				r=mid-1;
				res=mid;
			}else{
				l=mid+1;
			} 
		}
		ask[i].b=res;
	}
	sort(ask+1,ask+1+q,cmp);
	stack<int> s1,s2;
	int it2=1;
	for(int i=1;i<=m;i++){
		if(op[i]==0){
			while(!s1.empty()&&x[s1.top()]<=x[i]){
				bit.update(s1.top(),1);
				s1.pop();
			}
			s1.push(i);
		}else{
			while(!s2.empty()&&x[s2.top()]>=x[i]){
				bit2.update(s2.top(),1);
				s2.pop();
			}
			s2.push(i);
		}
		while(it2<=q&&ask[it2].r==i){
			int b=ask[it2].b,it=ask[it2].it;
			int ans1=(sum1[i]-sum1[b-1])-(bit.query(i)-bit.query(b-1));
			int ans2=(sum2[i]-sum2[b-1])-(bit2.query(i)-bit2.query(b-1));
			ans[it]=ans1+ans2;
			it2++;
		}
	}
	for(int i=1;i<=q;i++){
		cout<<ans[i]<<"\n";
	}
	return 0;
}
```
