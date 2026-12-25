秒对脑电波，爽啊。

考虑递归一下，设计函数 $solve(pos,val)$ 表示确定了重复的数下标集合为 $pos$ 值域集合为 $val$ 然后去确定答案，直接做分治大概是 $4 \times n$ 的，加上一些随机化后可以获得 $56$ 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rd(time(0));
bool chiedi(vector<int> S, int x);
int solve(vector<int> pos,vector<int> val){
    shuffle(pos.begin(),pos.end(),rd);
    vector<int> L,R;
    for(int i=0;i<pos.size()/2;i++) L.push_back(pos[i]);
    for(int i=pos.size()/2;i<pos.size();i++) R.push_back(pos[i]);
    vector<int> vL,vR;
    for(int x:val){
        int cnt=0;
        if(chiedi(L,x)==true){
            vL.push_back(x);
            cnt++;
        }
        if(chiedi(R,x)==true){
            vR.push_back(x);
            cnt++;
        }
        if(cnt==2) return x;
    }
    if(vL.size()==L.size()) return solve(R,vR);
    else return solve(L,vL);
}
int delibera(int N){
    vector<int> pos,val;
    for(int i=0;i<N;i++) pos.push_back(i),val.push_back(i);
    pos.push_back(N);
    return solve(pos,val);
}
```

考虑优化，注意到如果已经确定一个值不属于 $vL$ 集合，可以先默认其属于 $vR$ 集合，然后可能出现的差错是一个数加若同时在 $vL,vR$ 中出现会导致 $vR$ 中少一个数，但是 $vL$ 是没问题的，所以考虑先尝试递归 $solve(L,vL)$，如果失败了再尝试去对于 $vL$ 中每个值查询其是否在 $R$ 中出现，如果没找到答案再递归 $solve(R,vR)$，这个算法次数只比 $260$ 多一点点。

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rd(time(0));
bool chiedi(vector<int> S, int x);
int solve(vector<int> pos,vector<int> val){
    shuffle(pos.begin(),pos.end(),rd);
    vector<int> L,R;
    for(int i=0;i<pos.size()/2;i++) L.push_back(pos[i]);
    for(int i=pos.size()/2;i<pos.size();i++) R.push_back(pos[i]);
    vector<int> vL,vR;
    for(int x:val){
        if(chiedi(L,x)==true){
            vL.push_back(x);
        }else{
            vR.push_back(x);
        }
    }
    if(vL.size()==(int)L.size()-1) return solve(L,vL);
    else{
        for(int x:vL){
            if(chiedi(R,x)==true) return x;
        }
        return solve(R,vR);
    }
}
int delibera(int N){
    vector<int> pos,val;
    for(int i=0;i<N;i++) pos.push_back(i),val.push_back(i);
    pos.push_back(N);
    return solve(pos,val);
}
```

注意到如果相同的数在 $vL$ 中就会使得递归次数较少，所以分治的时候多给集合 $L$ 划分一些点即可通过，下面的代码中用的划分倍率是 $0.6$ 与 $0.4$。

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rd(114514);
bool chiedi(vector<int> S, int x);
int solve(vector<int> pos,vector<int> val){
    shuffle(pos.begin(),pos.end(),rd);
    shuffle(val.begin(),val.end(),rd);
    if(val.size()==1) return val[0];
    vector<int> L,R;
    int lim=max(1,(int)(pos.size()*0.6));
    for(int i=0;i<lim;i++) L.push_back(pos[i]);
    for(int i=lim;i<pos.size();i++) R.push_back(pos[i]);
    vector<int> vL,vR;
    for(int x:val){
        if(chiedi(L,x)==true){
            vL.push_back(x);
        }else{
            vR.push_back(x);
        }
    }
    if(vL.size()==(int)L.size()-1) return solve(L,vL);
    else{
        for(int x:vL){
            if(chiedi(R,x)==true) return x;
        }
        return solve(R,vR);
    }
}
int delibera(int N){
    vector<int> pos,val;
    for(int i=0;i<N;i++) pos.push_back(i),val.push_back(i);
    pos.push_back(N);
    return solve(pos,val);
}
```
