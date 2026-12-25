提供一种MRV启发式的迭代加深搜索解法。

因为都是小数点后不超过 5 位的实数，并且要判断倍数，我们完全可以先乘以1e5化为整数后再操作，以避免很多精度问题。

先预处理出关于每个数 $a_i$ 的合法候选 $v$ ，有两种情况:  
1. 如果一个候选数 $v$ 在 $[A,B]$ 中有连续的多个倍数，那么集合中一定存在它的两个相邻的倍数 $a_i$ 与 $a_j$ ，它们的差值 $abs(a_i-a_j)=v$，且 $a_i \bmod v = 0$。
2. $v$ 在 $[A,B]$ 中只有 $a_i$ 一个倍数，那么当 $a_i\times 2\gt B$ 时，$a_i$ 就是合法的 $v$。

判断候选数是否合法，只要看它在 $[A,B]$ 中的倍数是否都存在集合中。

接下来就可以搜索使用哪些候选数来组成这个集合了。

由于 DFS 无法保证最优解，BFS 的空间复杂度又容易过大，因此选用迭代加深搜索 IDA*。它有着 BFS 的最优性与 DFS 的空间优势。  
其实就是类似一层一层解锁搜索的深度，然后在里面 DFS 搜索答案，第一次搜到的答案，就可以保证是最优解之一。  
IDA*的复杂度为 $O(b^d)$（其中 $b$ 是搜索树的分支系数，也就是每个状态平均能扩展出几个新状态；$d$ 是目标所在的最小深度）。

一种很平凡的搜索方法，是每次枚举当前剩余最小数的候选数，在剩余集合中删掉所有它的倍数并进入下一层搜索，但是还不够优秀，会有点一直 TLE。

MRV 启发式（Minimum Remaining Values，最少剩余值），也可以叫最强约束优先（Most Constrained Variable）。  
最小值的候选数可能有很多，容易导致整个搜索树会变得非常大。  
因此我们每次挑选候选数最少的那个来操作，可以在初期减少大量分支，可以极大地优化时间（虽然真要论，好像也就是一个剪枝的思想）。

跑测试点最大不超过6ms
[评测记录](https://www.luogu.com.cn/record/282228018)
```cpp
#include <bits/stdc++.h>
using namespace std;
using namespace views;
#define int long long
constexpr double N = 1e5;

signed main()
{
    ios::sync_with_stdio(0),cin.tie(nullptr);
    cout<<fixed<<setprecision(5);
    int n;cin>>n;
    int l,r;cin>>l>>r;
    l=round(l*N),r=round(r*N);//对每个数*1e5，加上round避免转化时的误差影响
    vector<int>A(n),ans;//初始集合与答案数组
    for(auto&i:A){
        double x;cin>>x;
        i=round(x*N);
    }
    map<int,vector<int>>son;//记录每个数的候选数
    for(auto&x:A){//预处理
        vector<int>p;
        for(auto&y:A)if(x!=y){
            int v=abs(y-x);
            if(x%v==0)p.emplace_back(v);//情况1 与其它数的差值
        }
        if(x*2>r)p.emplace_back(x);//情况2 自己
        sort(p.begin(),p.end());
        p.erase(unique(p.begin(),p.end()),p.end());//排序并去重
        auto&pp=son[x];
        for(auto&v:p){//将合法的候选数挑出来
            if((r-l)/v>=(int)A.size())continue;//n<=50 如果候选数很小 直接枚举它的倍数会很花时间
            bool ok=true;
            int st=(l+v-1)/v,ed=r/v;
            for(int i=st;i<=ed;i++){//枚举倍数
                int s=v*i;
                if(!binary_search(A.begin(),A.end(),s)){//A已有序 可以直接用这个查看s是否存在
                    ok=false;
                    break;
                }
            }
            if(ok)pp.emplace_back(v);//所有倍数都在 那就是合法的候选数
        }
    }
    int tar=1;//当前搜索的解锁深度
    auto dfs=[&](this auto&&self,vector<int>&a,vector<int>&s){
        if(a.empty())return 1;//搜到了 就是最优解
        if(s.size()==tar)return 0;//层数到达限制了 返回
        int x=a.front();
        for(auto&i:a)if(son[i].size()<son[x].size())x=i;//找最候选数最少的
        for(auto&v:son[x]){//枚举它的候选数
            vector<int>b;//下一层的剩余集合
            for(auto&i:a)if(i%v)b.emplace_back(i);//在剩余集合中删去候选数的倍数
            s.emplace_back(v);//记录用了哪些候选数
            if(self(b,s))return 1;
            s.pop_back();
        }
        return 0;
    };
    while(!dfs(A,ans))tar++;
    for(auto&i:ans)cout<<i/N<<endl;
}   
```
