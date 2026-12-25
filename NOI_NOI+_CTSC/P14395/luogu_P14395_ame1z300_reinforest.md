## P14395 [JOISC 2016] 神经衰弱 / Memory2

### 题意

交互库有一个由 $0,0,1,1,2,2,3,3,4,4,\cdots,n-1,n-1$ 构成的长度为 $2n$ 的排列 $a$，你需要问出这个排列。

交互库还有一个由 $0,1,\cdots,n-1$ 组成的排列 $p$，你不需要问出这个排列。

每次询问，你可以询问两个下标 $(x,y)$，如果 $p_{a_x} > p_{a_y}$，交互库会返回 $a_y$，否则返回 $a_x$。

你需要在 $6n$ 次询问内确定这个排列。**交互库是非自适应的**。

### 题解

两个点没有什么性质，考虑三个点的情况：

假设询问 $(a,b),(b,c),(a,c)$，考虑以下两种情况：

- 三个都不同。这种情况不可能，因为 $p$ 序列的存在，导致 $p$ 最大的数无法显现出来；

- 存在两个相同，另外一个不同。设 $(a,b)$ 以及 $(b,c)$ 询问的结果是 $r$，$(a,c)$ 询问的结果是 $s$，那么我们容易确定 $a_b=r$。

  因为如果 $a_b \neq r$，那么要求 $a_a=a_c=r$，因此 $(a,c)$ 的询问结果应该是 $r$。

- 三个都相同，设三次询问的都是 $r$，那么我们不能从中看出更多信息，只能知道这三个数中存在 $2$ 个都是 $r$，另外一个数不同。为了找出那个不同的数，此时我们需要引入第四个数 $d$，并且询问 $(a,d)$，$(b,d)$，$(c,d)$，我们继续分类讨论：

  - 三次询问都相同，设此时询问的结果是 $s$：此时我们能够察觉到可能 $p_{a_d}$ 比这三个数都小，但是我们至少能够知道 $a_d=s$。

  - 三次询问存在一个数不同，剩下两个相同，设不同的那个询问 $(c,d)$ 结果是 $s$，相当于我们找到了这三个数中的那个不同的数 $a_c$，因此我们能够确定 $a_c=s$，$a_a=a_b=r$。

这样我们平均每次通过 $3$ 次操作就能确定 $1$ 个数，操作次数是 $6n$ 级别的。 

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 Rand(time(0));
int ans[105];
vector<int> id,out[105];
int Flip(int I, int J);
void Answer(int I, int J, int X);
void Solve(int T,int N){
    for(int i=0;i<2*N;i++){
        id.push_back(i);
    }
    shuffle(id.begin(),id.end(),Rand);
    while(id.size()>2){
        int a=id[0],b=id[1],c=id[2];
        int p1=Flip(a,b);
        int p2=Flip(a,c);
        int p3=Flip(b,c);
        auto it=id.begin();
        if(p1==p2 && p2==p3){
            assert(id.size()!=3);
            while(1){
                int d=id[3];
                int p4=Flip(a,d);
                int p5=Flip(b,d);
                int p6=Flip(c,d);
                if(p4==p5 && p5==p6){
                    ans[d]=p4;
                    id.erase(it+3);
                    continue;
                }else if(p4==p5){
                    ans[a]=ans[b]=p1;
                    id.erase(it+1);id.erase(it);
                }else if(p4==p6){
                    ans[a]=ans[c]=p3;
                    id.erase(it+2);id.erase(it);
                }else if(p5==p6){
                    ans[c]=ans[b]=p2;
                    id.erase(it+2);id.erase(it+1);
                }
                break;
            }
            continue;
        }else{
            if(p1==p2){
                ans[a]=p1;
                id.erase(it);
            }else if(p2==p3){
                ans[c]=p2;
                id.erase(it+2);
            }else if(p1==p3){
                ans[b]=p1;
                id.erase(it+1);
            }
        }
    }
    int q=Flip(id[0],id[1]);
    ans[id[0]]=ans[id[1]]=q;
    for(int i=0;i<2*N;i++){
        //cerr<<ans[i]<<" ";
        out[ans[i]].push_back(i);
    }
    for(int i=0;i<N;i++){
        Answer(out[i][0],out[i][1],i);
    }
}
/*
1 3 10000
0 1 2
1 0 2 0 1 2
 */
```
