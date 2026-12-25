# 题意

$n\times n$ 的网格，每个格子有石子，总数为 $n^2$ 个（保证最后每格恰好有 $1$ 颗石子）。每次操作可以把一颗石子移到其他任意位置：同行或同列为 $1$ 次，不同行或同列为 $2$ 次。求最少操作次数，使每格恰好 $1$ 颗石子。

# 思路

因为要从一个点转移到另一个点，我们可以想到**网络流**。设默认空格子为 $2$ 步（即假设每个格子都是与石子多的那组不同行或列），然后最大化 $1$ 步的数量。最后答案就是 $2 \times$ 空格子数量 $-$ 最大步数。最大步数就是求可以从同行或同列的多余格子得到石子的最大数量。那么，我们应该怎么建图呢？

# 建图

源点 $S$ 和多余格子 $(i,j)$ 建边。

条件：$a_{i,j}>1$。

容量：$a_{i,j}-1$（表示该格子可以移出多少颗石子）。

接着多余格子 $(i,j)$ 和行 $i$、列 $j$ 连边。

多余格子指的就是有多的石头的格子。

容量：$\infty$。

含义：该格子的石子可以移到同行或同列的任意空格子，也就是把多的石子移到同行同列的格子。

:::info[code]
```cpp
if (mp[i][j])
{
    add_flow(s, id, mp[i][j] - 1);
    add_flow(id, N * N + i, INF);
    add_flow(id, N * N + N + j, INF);
}
// mp 就是 a。
// 有人就要问了，这个id是啥东西，id就是在网格中的序号。
```
:::

然后行 $i$ 和空格子 $(i,j)$ 建边，列 $j$ 和空格子 $(i,j)$ 建边。

条件：$a_{i,j}=0$ 。

容量：$1$ 。

含义：该空格子可以从同行或同列的多余格子接收石子。

最后空格子 $(i,j)$ 和汇点 $T$ 建边。

条件：$a_{i,j}=0$。

容量：$1$。

含义：该空格子最多接收 $1$ 颗石子。

:::info[code]
```cpp
else if (mp[i][j] == 0)
{
    ++cnt;
    add_flow(N * N + i, id, 1);
    add_flow(N * N + N + j, id, 1);
    add_flow(id, t, 1);
}
```
:::

最后跑一遍网络最大流就行了，输出 $2\times$ 空格数量 $-\text{maxflow}$ 即可。

# 代码

:::info[ACcode]
```cpp
#include <algorithm>
#include <array>
#include <atomic>
#include <bitset>
#include <cassert>
#include <cctype>
#include <cerrno>
#include <cfenv>
#include <cfloat>
#include <chrono>
#include <cinttypes>
#include <climits>
#include <clocale>
#include <cmath>
#include <complex>
#include <condition_variable>
#include <csetjmp>
#include <csignal>
#include <cstdarg>
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <ctime>
#include <cuchar>
#include <cwchar>
#include <cwctype>
#include <deque>
#include <exception>
#include <forward_list>
#include <fstream>
#include <functional>
#include <future>
#include <initializer_list>
#include <iomanip>
#include <ios>
#include <iosfwd>
#include <iostream>
#include <istream>
#include <iterator>
#include <limits>
#include <list>
#include <locale>
#include <map>
#include <memory>
#include <mutex>
#include <new>
#include <numeric>
#include <ostream>
#include <queue>
#include <random>
#include <ratio>
#include <regex>
#include <set>
#include <sstream>
#include <stack>
#include <stdexcept>
#include <streambuf>
#include <string>
#include <system_error>
#include <thread>
#include <tuple>
#include <type_traits>
#include <typeindex>
#include <typeinfo>
#include <unordered_map>
#include <unordered_set>
#include <utility>
#include <valarray>
#include <vector>
#define ST std
using namespace ST;
#define int long long
#define IL inline
#define CE constexpr
#define STU struct
#define FOR while
#define RET return
#define TF typedef
#define PRT printf
#define AKIOI 0
#define GC getchar_unlocked
#define DF default
CE int aaa=251012;
CE int aab=2*1.2e5+10;
CE int aac=LLONG_MAX>>1;
int aad,aae,aaf,aag;
namespace QIO{
    static char acn[1<<25],*acp=acn,*acq=acn;
    #define _Q(c) ((unsigned)((c)^060)>>1<5)
    IL char acr(){
        if(acp==acq){acq=(acp=acn)+fread(acn,1,1<<25,stdin);if(acp==acq)RET EOF;}
        RET *acp++;
    }
    IL int aah(){
        int abi=AKIOI,abj=1;char abk=acr();
        FOR(!_Q(abk)){if(abk==055)abj=-1;abk=acr();}
        FOR(_Q(abk)){abi=(abi<<3)+(abi<<1)+(abk^060);abk=acr();}
        RET abi*abj;
    }
}
TF STU aai{ int aal,aam,aan; aai()=DF; aai(int aao,int aap,int aaq):aal(aao),aam(aap),aan(aaq){} }aaj;
vector<aaj> aar[aaa]; int aas[aaa],aat[aaa],aau[aaa],aav[aaa],aaw[aaa]; stack<int> aax[aaa]; int aay;
IL void aaz(int aba,int abb,int abc){ aar[aba].emplace_back(abb,abc,aar[abb].size()); aar[abb].emplace_back(aba,AKIOI,aar[aba].size()-1); }
IL int abd(int abe){
    bool abf=(abe==aaf);
    for(auto &abg:aar[abe]){
        int &abh=abg.aal,&abi=abg.aam,&abj=abg.aan;
        if(!abi||(!abf&&aau[abe]!=aau[abh]+1)||aau[abh]==aac)continue;
        int abk=abf?abi:min(abi,aav[abe]);
        if(abh!=aaf&&abh!=aag&&!aav[abh]){ aax[aau[abh]].push(abh); aay=max(aay,aau[abh]); }
        aav[abe]-=abk; aav[abh]+=abk; abi-=abk; aar[abh][abj].aam+=abk;
        if(!aav[abe])RET AKIOI;
    }
    RET 1;
}
IL void abl(int abm,int abn){
    aau[abm]=aac;
    for(auto &abg:aar[abm]) if(abg.aam) aau[abm]=min(aau[abm],aau[abg.aal]);
    ++aau[abm];
    if(aau[abm]<abn){ aax[aau[abm]].push(abm); aay=max(aay,aau[abm]); ++aaw[aau[abm]]; }
}
IL bool abo(int abp){
    for(int abq=1;abq<=abp+9;++abq)aau[abq]=aac;
    queue<int> abr; abr.push(aag); aau[aag]=AKIOI;
    FOR(!abr.empty()){
        int abs=abr.front(); abr.pop();
        for(auto &abt:aar[abs]){
            int &abu=abt.aal,&abv=abt.aan;
            if(aar[abu][abv].aam&&aau[abu]>aau[abs]+1){ aau[abu]=aau[abs]+1; abr.push(abu); }
        }
    }
    RET aau[aaf]!=aac;
}
IL int abw(){ FOR(aay>-1&&aax[aay].empty())--aay; RET aay==-1?AKIOI:aax[aay].top(); }
IL int abx(int aby){
    if(!abo(aby))RET AKIOI;
    for(int abz=1;abz<=aby+9;++abz)aaw[abz]=AKIOI;
    for(int aca=1;aca<=aby;++aca) if(aau[aca]!=aac) ++aaw[aau[aca]];
    aau[aaf]=aby; abd(aaf);
    int acc;
    FOR((acc=abw())){
        aax[aay].pop();
        if(abd(acc)){
            if(!--aaw[aau[acc]]){
                for(int acb=1;acb<=aby;++acb) if(acb!=aaf&&aau[acb]>aau[acc]&&aau[acb]<aby+1) aau[acb]=aby+1;
            }
            abl(acc,aby);
        }
    }
    RET aav[aag];
}
CE int acd=5e2+10; int ace[acd][acd];
IL void acf(){
    int acg=QIO::aah();
    for(int ach=1;ach<=acg;++ach) for(int aci=1;aci<=acg;++aci) ace[ach][aci]=QIO::aah();
    aad=acg*acg+2*acg+2; aaf=AKIOI; aag=aad-1; int ack=AKIOI;
    for(int ach=1;ach<=acg;++ach) for(int aci=1;aci<=acg;++aci){
        int acj=(ach-1)*acg+aci;
        if(ace[ach][aci]){
            aaz(aaf,acj,ace[ach][aci]-1);
            aaz(acj,acg*acg+ach,aac);
            aaz(acj,acg*acg+acg+aci,aac);
        }else if(ace[ach][aci]==AKIOI){
            ++ack;
            aaz(acg*acg+ach,acj,1);
            aaz(acg*acg+acg+aci,acj,1);
            aaz(acj,aag,1);
        }
    }
    PRT("%lld\n",2*ack-abx(aad));
}
signed main(){ acf(); RET AKIOI; }
```
:::
