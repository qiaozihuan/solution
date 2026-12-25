奶龙题，但奶龙的是我。

## Subtask 1 

直接做出来 $[100,200]$ 的所有蛋糕，这时你的蛋糕一定在开头，直接对每一个 $[101,200]$ 的蛋糕问 `({0,1},{i})`，如果等于 $0$ 就直接问出来了，$100$ 次就能问出来。

## Subtask 2 

做蛋糕 $4,6$，然后问 `({0,1},{2})`，问出来 $-1$ 就是 $1$，$0$ 就是 $2$，$1$ 就是 $3$。

## Subtask 3

容易想到二进制，我们做出来 $1,2,4,8,\cdots,2^{k-1},x,2^k,\cdots$ 这样的形式，这个 $x$ 是你要找的蛋糕，我们先考虑从后向前询问来确定 $x$ 的位置，具体地，我们有式子 $\sum_{i=0}^{k-1}2^i = 2^k -1$，所以当 $x$ 还在前面时，我们问 `({0,1,...,i-1},{i}) `的返回值一定是 $1$，如果返回值为 $0$ 则说明 $x = 2^i -1$，如果为 $-1$ 则说明 $x$ 处在 $i+1$ 的位置，$x \in [2^x,2^{x+1})$。

问到 $-1$ 之后，我们就考虑往前收集贡献，因为前面的一定是 $2$ 的幂次了，每次往集合里面多加一个数，问一下确定每一位。

分析一下次数相当于每一个元素问了一次，精细实现可以做到 $30$ 次。

## Subtask 4

容易注意到 $3^7 > 2000$，考虑如何每一次让范围缩小至原来的 $\frac{1}{3}$，考虑将 $[1,2000]$ 的蛋糕都做出来，我们要寻找这个序列中存在连续的两个数的位置。

考虑当前范围为 $[L,R]$ 找到长度为 $\frac{Len}{3}$ 的前后缀 $[L,m_1],[m_2,R]$，询问 `({L,R},{m1,m2})`，结果为 $0$ 说明在中间，结果为 $1$ 说明在前缀，结果为 $-1$ 说明在后缀。

精细实现可以做到 $7$ 次。

```cpp
#include <bits/stdc++.h>
using namespace std;
// #include "cake.h"
int compare_tastiness(std::vector<int> S1, std::vector<int> S2);
int ask(vector<int> S1,vector<int> S2){
    return compare_tastiness(S1,S2);
}
std::vector<int> bake_cakes(int N, int W, int K){
    if(K==100){
        vector<int>vec;
        for(int i=0;i<=W;i++)vec.push_back(W+i);
        return vec;
    }
    if(K==1){
        return {4,6};
    }
    if(K==30){
        vector<int>vec;
        for(int i=0;i<30;i++)vec.push_back(1<<i);
        return vec;
    }
    if(K==7){
        vector<int>vec;
        for(int i=1;i<=2000;i++)vec.push_back(i);
        return vec;
    }
}
int find_tastiness(int m, int W, int K){
    if(K==100){
        for(int i=2;i<=m;i++){
            int opt=ask({0,1},{i});
            if(opt==0)return i-1;
        }
    }
    if(K==1){
        int opt=ask({0,1},{2});
        if(opt==0)return 2;
        if(opt==-1)return 1;
        if(opt==1)return 3;
    }
    if(K==30){
        for(int i=29;i;i--){
            vector<int>vec;
            for(int j=i-1;j>=0;j--)vec.push_back(j);
            int opt=ask(vec,{i});
            if(opt==1)continue;
            if(opt==0){
                if(i<29)return (1<<i)-1;
                if(ask({0},{1})==0)return 1;
                return (1<<i)-1;
            }
            if(opt==-1){
                int ans=(1<<i);
                vector<int>vec;
                vec.push_back(i);
                for(int j=i-1;j>=0;j--){
                    vec.push_back(j);
                    int opt=ask(vec,{i+1});
                    if(opt==-1)ans+=(1<<j);
                    if(opt==0)return ans+(1<<j);
                    if(opt==1)vec.pop_back();
                }
                return ans;
            }
        }
    }
    if(K==7){
        int L=0,R=2000;
        while(L+3<=R){
            int k=(R-L+2)/3+1;
            int m1=L+k-1,m2=R-k+1;
            int opt=ask({L,R},{m1,m2});
            if(opt==0)L=m1,R=m2;
            if(opt==1)R=m1;
            if(opt==-1)L=m2;
        }
        if(L==R)return L;
        if(L+1==R){
            return L+1;
        }
        if(L+2==R){
            int opt=ask({L},{L+1});
            if(opt==0)return L+1;
            return L+2;
        }
    }
}
/*
g++ grader.cpp cake.cpp -o cake.exe -O2 -std=c++14 -static
.\cake.exe

*/
```
