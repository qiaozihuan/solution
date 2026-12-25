提供一个十分好写的写法，先像其他题解那样先枚举三种颜色出现次数的最大值，次大值和最小值 $tot_{i,1},tot_{i,2},tot_{i,3}$，设 $s1_i=tot_{i,1}-tot_{i,3},s2_i=tot_{i,1}-tot_{i,2}$，最终就是要统计满足 $s2_{r}-k \le s2_{l-1} \le s2_{r},s1_{l-1}+k=s1_{r}$ 的最大的 $r-l$。推导过程可以看其他题解的，本题解主要讲解的是实现部分。

那么首先开个桶记录每个 $i$ 的 $s1_i$，那么考虑枚举 $s1_r$，则 $l-1$ 只能再 $s1_r-k$ 的桶内，考虑给这两个桶内的下标按 $s2_i$ 排序，开一个堆，然后枚举右端点，每次加入还未加入的满足 $s2_{l-1}\le s2_r$ 的 $l-1$，然后查询堆顶，如果不满足 $s2_{r}-k \le s2_{l-1}$ 的限制就直接弹掉，这样写十分方便（线段树写法太史了），时间复杂度也是 $O(n \log n)$ 的。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,k,p[4],c[200010],tot[200010][4],s2[200010];
vector<int> v[400010];
bool cmp(int x,int y){
	return s2[x]<s2[y];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	for(int i=1;i<=3;i++)p[i]=i;//准备枚举每一种颜色的数量的大小关系 
	for(int i=1;i<=n;i++){
		cin>>c[i];
		tot[i][1]=tot[i-1][1]+(c[i]==p[1]);
		tot[i][2]=tot[i-1][2]+(c[i]==p[2]);
		tot[i][3]=tot[i-1][3]+(c[i]==p[3]);
	}
	if(max({tot[n][1],tot[n][2],tot[n][3]})-min({tot[n][1],tot[n][2],tot[n][3]})<=k){//先统计整个序列本身是否满足条件 
		cout<<n;
		return 0;
	}
	int ans=0;
	do{
		for(int i=0;i<=n*2;i++)v[i].clear();//清空桶 
		for(int i=0;i<=n;i++){//不要忘了把0也加入桶 
			if(i){//记录前缀和 
				tot[i][1]=tot[i-1][1]+(c[i]==p[1]);
				tot[i][2]=tot[i-1][2]+(c[i]==p[2]);
				tot[i][3]=tot[i-1][3]+(c[i]==p[3]);
			}
			s2[i]=tot[i][1]-tot[i][2];//计算s2 
			int s1=tot[i][1]-tot[i][3];//计算s1  
			v[s1+n/*防止有负数*/].push_back(i);//把i放进桶 
		}
		for(int i=0;i<=n*2;i++)sort(v[i].begin(),v[i].end(),cmp);//先给每个桶排序 
		for(int p=k;p<=n*2;p++)if(!v[p].empty()&&!v[p-k].empty()){//枚举s1[r]=p的r 
			int j=0;
			priority_queue<int,vector<int>,greater<int>> q;
			for(int r:v[p]){//按s2[i]升序枚举r 
				while(j<v[p-k].size()&&s2[v[p-k][j]]<=s2[r]){//把s2[l-1]<=s2[r]的数塞进堆
					q.push(v[p-k][j]);
					j++;
				}
				while(!q.empty()&&s2[q.top()]<s2[r]-k)q.pop();//贪心地查找堆顶，如果不合法就弹掉 
				if(!q.empty()){
					int l=q.top();
					if(s2[l]<=s2[r])ans=max(ans,r-l);//统计答案 
				}
			}
		}
	}while(next_permutation(p+1,p+4));
	cout<<ans;
	return 0;
}
```
