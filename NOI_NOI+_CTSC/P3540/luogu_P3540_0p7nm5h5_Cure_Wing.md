[P3540 [POI2012] SQU-Squarks](https://www.luogu.com.cn/problem/P3540)

### 解法

首先我们我们对读入的若干个和进行从小到大排序，得到有序数列 $a_{1\sim\frac{n\times(n-1)}{2}}$。

在定义答案序列为 $b_{1\sim n}$，并且 $b_i$ 从小到大排序。

那么如果我们知道了 $b_1$，由于此时 $a$ 中最小值一定是 $b_1+b_2=a_1$，那么 $b_2$ 我们就知道了。

此时我们把 $b_1+b_2$ 从原序列中去除，那么剩下的最小值一定是 $b_1+b_3$，于是我们就知道了 $b_3$。

接下来我们要求 $b_4$，那么我们会想知道 $b_1+b_4$，而可能比 $b_1+b_4$ 小的有 $b_2+b_3,b_1+b_3$，把它们删掉后 $a$ 中的最小值就一定是 $b_1+b_4$，$b_4$ 也知道了。

以此类推，$b$ 数组就求解出来了，而且单调不降。

但是我们不知道 $b_1$。

回到最初的条件，我们一定知道的是 $b_1+b_2=a_1$，因为它最小；$b_1+b_3=a_2$，因为它次小。但是这个方程组有三个未知数，只有两个方程，不能解。于是想到去找 $b_2+b_3$ 的值，这样就可以解出这三个数了。而 $b_2+b_3$ 一定存在于 $a$ 中，可以暴力枚举寻找。

但是这样总复杂度 $O(n^2\times n^2)=O(n^4)$，显然超时。

仔细想想，$b_2+b_3$ 在 $a$ 数组的位置一定不会特别靠后，因为比它小的只可能有 $b_1+b_i$，所以 $b_2+b_3$ 的位置一定在前 $n$ 位之内。也就是说我们枚举的时候只需要枚举前 $3\sim n$ 个位置就可以了，复杂度降为 $O(n^3)$。

但是这些只是可能的情况，在计算过程中和序列求解后序列不一定会合法或存在甚至重复，要注意特判和检验。

实现的时候这里用了 `multiset` 维护 $a$ 数组，实际复杂度 $O(n^3\log^2n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<set>
#include<map>
using std::cin;using std::cout;
constexpr int N=305;
int n,a[N*N],m,ans[N][N],cnt,s[N*N],c;
std::map<int,int>p;
signed main(){
	freopen("problem.in","r",stdin);
	freopen("problem.out","w",stdout);
	std::ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
    cin>>n;m=n*(n-1)/2;
    for(int i=1;i<=m;++i) cin>>a[i];
    std::sort(a+1,a+m+1);
    for(int o=3;o<=n;++o){//枚举 b2+b3 的可能值
        std::multiset<int>q;
        for(int i=1;i<=m;++i) q.insert(a[i]);
        int b=(a[1]+a[2]+a[o])/2;
        ans[cnt][1]=b-a[o];ans[cnt][2]=b-a[2];ans[cnt][3]=b-a[1];//求解前三个数
        if(ans[cnt][1]<=0||p[ans[cnt][1]]) continue;//特判元素不合法或重复出现（因为 b 求解出来一定单调不降，所以第一个数为正 b 可能合法，但其非正 b 一定不合法）
        //至于重复出现的序列只需判第一个数，根据上面的方程求解，会发现 b1 决定所有的 bi
        p[ans[cnt][1]]=1;
        bool flag=1;
        for(int i=1;i<3;++i)
            for(int j=i+1;j<=3;++j){
                auto k=q.find(ans[cnt][i]+ans[cnt][j]);
                if(k==q.end()){//特判无解
                    flag=0;
                    break;
                }
                q.erase(k);//删除可能小于 b1+b4 的数。
            }
        if(!flag) continue;
        for(int i=4;i<=n;++i){
            ans[cnt][i]=*q.begin()-ans[cnt][1];
            q.erase(q.begin());
            for(int j=2;j<i;++j){
                auto w=q.find(ans[cnt][j]+ans[cnt][i]);
                if(w==q.end()){//特判无解
                    flag=0;
                    break;
                }
                q.erase(w);//删除可能小于 b1+b(i+1) 的数。
            }
            if(!flag) break;
        }
        if(flag){//检验序列是否合法
            c=0;
            for(int i=1;i<n;++i)
                for(int j=i+1;j<=n;++j)
                    s[++c]=ans[cnt][i]+ans[cnt][j];
            std::sort(s+1,s+c+1);
            for(int i=1;i<=m;++i){
                if(s[i]!=a[i]){
                    flag=0;
                    break;
                }
            }
        }
        cnt+=flag;
    }
    cout<<cnt<<'\n';//有序输出答案
    for(int i=0;i<cnt;++i)
        for(int j=1;j<=n;++j)
            cout<<ans[i][j]<<(j==n?'\n':' ');
    return 0;
}
```
