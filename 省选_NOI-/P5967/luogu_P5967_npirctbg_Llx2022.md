# P5967 [POI2016] Korale

[P5967 [POI2016] Korale](https://www.luogu.com.cn/problem/P5967)

# **题意**

给定 $n$ 个物品，第 $i$ 个物品有价值 $a_i$，请求出第 $k$ 小的方案价值总和，及构成方案的集合，方案不同当且仅当价值以及集合元素不同。

注：
- 若价值相同，则按字典序排序。
- 空集也算是一种方案。

$1\le n\le 10^6$，$1\le k\le 
\min(2^n,10^6)$，$1\le a_i\le 10^9$。

考虑到很难同时求出方案集合和集合元素之和，因此我们不妨将两问分开求。

# **第一问：求第 $k$ 小方案的价值**

枚举的复杂度过于巨大，而他只是让求 $k$ 小，那我们可以类似于贪心的去考虑。

将 $a_i$ 按从小到大排序，次小的集合一定是由价值更小的得到的，我们可以借助小根堆，我们保证堆顶一定是当前最小，因此先往堆里放进最小元素，我们考虑集合得依赖关系，如果对于某个元素，只有该元素成为了前 $k$ 小，他才可能对后续元素有贡献，因此对每个元素 $a_{i+1}$ 有如下情况：
我们借助二元组 $(sum,i)$ 来表示一组集合。

- 加入 $(sum+a_{i+1},i+1)$
- 删除原先并加入 $(sum+a_{i+1}-a_i,i+1)$


我们可以把它考虑为一个 $01$ 串，$0$ 表示不选，$1$ 表示选。那么第一小肯定是 $10000$，经过若干轮，若当前堆顶成为了这样 $10010101$，考虑下一个元素，加入他可能会成为下一个前 $k$ 小，代替他也是可能会成为下一个前 $k$ 小，只有者两种情况会对前 $k$ 小可能有贡献，因此显然这一定是不重不漏的。

**注意这里空集也算一种方案，我们就先让他去掉即可。**

因此第一问我们求得了 $k$ 小价值，以及有几个集合都是这个价值。

# **第二问：求 $ans$ 价值下的第 $cnt$ 个方案**

考虑暴力搜索，如果是暴力的话我们肯定是枚举一个点是否加入集合，然后选编号更小的节点能构成答案的集合，这样枚举的复杂度过高，我们考虑用线段树优化。可以在线段树上二分，具体的就是每次选择离自己最近的且合法的点，因此线段树只需要保存区间最小值即可，如果区间内的最小值都 $>$ 当前需要的贡献，那一定是不合法的，肯定也就不加了，然后我们就可以找到了合法且满足字典序最小的位置，然后依次判断即可，每次找到一个合法的我们就减一下 $cnt$，到 $0$ 的时候一定也就是合法的。
考虑复杂度若某个点每次我们选择一定是最优的，不会超过 $\min(2^n,10^6)$（因为暴力枚举不就是 $2^n$ 次方，而优化相当于去掉了大量的不合法状态顶多也就是只有 $1e6$ 次），因此线段树上二分的复杂度是 $\log n$，然后依次枚举最多也只有 $k$ 次，因此复杂度就是 $k \log n$。

线段树二分具体如下：
```cpp
//我们要查询的是[x,n]合法的最左边的位置
int query(int u,int ql,int x){
    if(ql<=tr[u].l){
        //不合法跳过
        if(tr[u].mn>x) return 0;
        //找到了返回
        if(tr[u].l==tr[u].r) return tr[u].l;
    }
    //以下类似于二分
    int mid=tr[u].l+tr[u].r>>1;
    if(ql<=mid){
        int t=query(u<<1,ql,x);
        if(t) return t;
    }
    return query(u<<1|1,ql,x);
}

```
总的复杂度是 $O(n\log n + k \log k +k\log n)$


**记得开O2**
# code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1E6+8;
#define int long long
template<typename T>inline void read(T &x){
	x=0;T f=1;char ch=getchar();
	while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=getchar();}
	while(ch>=48&&ch<=57){x=x*10+ch-48;ch=getchar();}
	x*=f;
}
template<typename T>inline void write(T x) {
	if(x<0) putchar('-'),x=-x;
	if(x>9) write(x/10);
	putchar(x%10+48);
}
int n,k;
int a[N],b[N];
struct node{
	int sum,i;
	bool operator<(const node &a)const{
		return sum>a.sum;
	}
};
priority_queue<node>q;
int ans,cnt;
struct tree{
    int l,r;
    int mn;
}tr[N<<2];
void pushup(int u){
    tr[u].mn=min(tr[u<<1].mn,tr[u<<1|1].mn);
}
void build(int u,int l,int r){
    tr[u].l=l;
    tr[u].r=r;
    tr[u].mn=0;
    if(l==r){
        tr[u].mn=a[l];
        return ;
    }
    int mid=l+r>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    pushup(u);
}
//查询[x,n]最左边的位置
int query(int u,int ql,int x){
    if(ql<=tr[u].l){
        //不合法跳过
        if(tr[u].mn>x) return 0;
        //找到了返回
        if(tr[u].l==tr[u].r) return tr[u].l;
    }
    //以下类似于二分
    int mid=tr[u].l+tr[u].r>>1;
    if(ql<=mid){
        int t=query(u<<1,ql,x);
        if(t) return t;
    }
    return query(u<<1|1,ql,x);
}
int top,st[N];
void dfs(int l,int res){
    if(!res){
        cnt--;
        if(!cnt){
            for(int i=1;i<=top;i++){
                write(st[i]),putchar(' ');
            }
            exit(0);
        }
    }
    for(int i=l+1;i<=n;i++){
        i=query(1,i,res);
        //找不到就返回重新进行查找
        if(!i) return ;
        st[++top]=i;
        dfs(i,res-a[i]);
        --top;
    }
}
signed main(){
	read(n),read(k);
	k--;//减去空集
	if(k==0){
		puts("0");
		return 0;
	}
	for(int i=1;i<=n;i++){
		read(a[i]);
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	q.push({b[1],1});
    //一定是由小的更新大的，因此每次弹出最小，k次之后一定可以找到答案
    //还有是字典序最小
	for(int i=1;i<=k;i++)
	{
		node now=q.top();
        q.pop();
		if(now.sum==ans)cnt++;
		else ans=now.sum,cnt=1;
		if(now.i==n)continue;
        //选当前
		q.push({now.sum+b[now.i+1],now.i+1});
		//反悔操作
        q.push({now.sum+b[now.i+1]-b[now.i],now.i+1});
	}
    build(1,1,n);
    write(ans);
    putchar('\n');
    dfs(0,ans);
	return 0;
}
```
