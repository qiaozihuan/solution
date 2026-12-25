思路是从 [myyes](https://www.luogu.com.cn/user/337548) 老师那里学的。

于是把四川话翻译为了普通话再讲一遍。

---

题面比较神秘、崇高、恐怖、伟大、庄严，我们先翻译一下题意。

$n$ 种颜色，每种颜色 $m$ 个数。

我们称一个子序列“好”，当且仅当其为恰好有 $[1,n]$ 的数各 $1$ 个。

你可以查询若干个数中可以凑出多少“好”的子序列。

要求你在至多 $50000$ 次查询中将原本 $n \times m$ 个数分为 $m$ 个“好”的子序列。

$n \le 400,m \le 25$。

---

经典的二分串法，至少我喜欢这样称呼。

先考虑暴力怎么写。

枚举当前数要放在哪一个串上。

考虑如何检查：若**除去**这个数和当前串上的所有数之后，剩下的数可以组成 $m-1$ 个子序列，则说明当前没有出现重复的数，我们将当前数放在这个串里。

---

然而这样会询问 $nm^2$ 次，远大于我们可接受的 $50000$ 次。

考虑如何优化。

我们发现，$50000$ 比较像 $nm \log m$ 这个量级的，我们尝试使用二分法。

所以只需要思考如何更改我们的检查方式就好。

思考：如果当前串应该放在第 $i$ 个串，那么前 $i$ 个串有什么性质？

不难想到：若二分的节点是 $mid$，若**除去**前 $mid$ 串和当前点的数之后：

- 若剩下的数可以组成 $m-mid$ 串，则前 $mid$ 串不会因为加入当前数而出现重复的数，我们将右端点设置为 $mid$

- 否则证明前 $mid$ 串出现了重复的部分，我们把左端点设置为 $mid+1$。

---

查询的时候直接暴力放入就好了，因为 $O(n^2m^2\log m)$ 是大约 $5 \times 10^8$ 的，题目开了 $10$ 秒，而交互库其实挺快的，这个时间限制随便跑。

以下是代码。

:::success[代码]
```cpp
//belong=交互(lzqr5glx)
#include<bits/stdc++.h>
using namespace std;

const int N=405,M=25,K=1e4+5;
vector<int> ans[M];
int n,m;bool tag[K];

//int Query(vector<int> &x){
//	cout<<"Query:";
//	for(int i=0;i<x.size();i++) cout<<x[i]<<" ";
//	puts("");
//	int tmp;cin>>tmp;
//	return tmp;
//}
//void Answer(vector<int> &a){
//    for(int i=0;i<a.size();i++) cout<<a[i]<<" ";
//    puts("");
//}
int Query(const std::vector<int> &x);
void Answer(const std::vector<int> &a);

inline int check(int x,int now){//抛开前 x 串和 now，询问还可以组成多少串
    for(int i=1;i<=n*m;i++) tag[i]=1;
    for(int i=1;i<=x;i++)
        for(int j=0;j<ans[i].size();j++) tag[ans[i][j]]=0;
    vector<int> v;tag[now]=0;
    for(int i=1;i<=n*m;i++)
        if(tag[i]) v.push_back(i);
    return Query(v);
}

inline int get(int x){//把 x 放入对应串
    int l=1,r=m;
    while(l<r){
        int mid=((l+r)>>1);
        if(check(mid,x)>=m-mid) r=mid;
        else l=mid+1;
    }
    return l;
}

void Solve(int N,int M){
    n=N,m=M;
    for(int i=1;i<=n*m;i++) ans[get(i)].push_back(i);
    for(int i=1;i<=m;i++) Answer(ans[i]);
}

//int main(){Solve(3,2);}
```
:::
