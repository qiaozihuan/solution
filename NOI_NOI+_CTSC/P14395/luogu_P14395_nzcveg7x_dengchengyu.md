# P14395 [JOISC 2016] 神经衰弱 / Memory2

我们考虑找到 $P$ 最大（或者次大）的值及其位置。这样之后可以用 $2N$ 次询问扫一遍得到所有数。

发现对于三个数，它们构成的三组询问中，必定有至少两组询问的回答是相同的，这样可以每次去掉三个数中最小数。

维护前 $i$ 个数中 $P$ 最大和次大的下标 $x,y$，以及它们之间的答案 $A$，每次不断添加数 $i$。

>  初始时 $x=0,y=1,A=q(x,y)$。扫 $i=[2,2N)$，每次询问 $B=q(x,i),C=q(y,i)$，若 $A=B\ne C$ 则 $(x,y,A)\gets(y,i,C)$，$A=C\ne B$ 和 $B=C\ne A$ 的情况同理。

考虑特殊情况：$A=B=C$。这说明 $x,y,i$ 中有两个数相同，并且比另一个数小。为了解决这种情况，我们引入一种新的状态 $(x,y,z,A)$，再考虑转移。

发现如果 $a_i<a_x=a_y<a_z$ 时，询问会得到 $0$ 个 $A$，状态不变；否则一定得到两个 $A$，假若剩下一个为 $q(z,i)=B$ 则状态变成 $(z,i,B)$。

于是我们只需要询问两次，询问 $B=q(x,i),C=q(y,i)$。

> 若 $B=C\ne A$ 则状态不变；若 $B=C=A$ 则状态变成 $(z,i,q(z,i))$；若 $B=A\ne C$ 则状态变成 $(y,i,C)$，$C=A\ne B$ 与这种同理。但是第二种情况需要三次询问，我们希望做到两次询问，发现第二种情况出现时，一定有 $a_x=a_y=A$，于是后面可以不扫这两个位置，这样就满足了。

最后先用 $x$ 与所有未确定的数扫一遍询问。然后确定次大值和最大值需要分类讨论。

>  分成以下几类，记 $mx$ 表示满足 $P_{mx}=N-1$：
>
> 1. 最后剩下 $(x,y,z,A)$ 且 $a_x=A\ne mx$。
> 2. 最后剩下 $(x,y,z,A)$ 且 $a_x=mx$。
> 3. 最后剩下 $(x,y,A)$ 且 $a_x=a_y=A\ne mx$。
> 4. 最后剩下 $(x,y,A)$ 且 $a_x=A\ne mx,a_y=mx$。
> 5. 最后剩下 $(x,y,A)$ 且 $a_x=mx,a_y=A\ne mx$。
> 6. 最后剩下 $(x,y,A)$ 且 $a_x=a_y=A=mx$。

询问次数 $\le 6N$，实际最大点是 $295$ 次。


```cpp
#include <bits/stdc++.h>
using namespace std;

void Solve(int T,int N) {
    static int ok[105],ans[105],bz[105];
    int x=0,y=1,z=-1,A=Flip(x,y);
    for(int i=2;i<2*N;++i) {
        if(z==-1) {
            int B=Flip(x,i),C=Flip(y,i);
            if(A==B && A!=C) x=i,A=C;
            else if(A==C && A!=B) y=i,A=B;
            else if(B==C && A!=B) ;
            else z=i;
        }
        else {
            int B=Flip(x,i),C=Flip(y,i);
            if(B!=A && C!=A) ;
            else if(A==B && A==C) {
                ok[x]=ok[y]=1,ans[x]=ans[y]=A;
                x=z,y=i,z=-1,A=Flip(x,y);
            }
            else {
                if(B!=A) y=i,z=-1,A=B;
                else x=i,z=-1,A=C;
            }
        }
    }
    if(z!=-1) {
        int u=-1;
        for(int i=0;i<2*N;++i) {
            if(i!=x && i!=y && i!=z && !ok[i]) {
                ans[i]=Flip(x,i);
                if(ans[i]==A) u=i;
            }
        }
        if(u==-1) {
            for(int i=0;i<2*N;++i) bz[ans[i]]++;
            int mx=0;
            for(int i=0;i<N;++i) if(bz[i]==1) mx=i;
            ans[x]=mx,ans[y]=ans[z]=A;
            cerr<<"1\n";
        }
        else {
            for(int i=0;i<2*N;++i) bz[ans[i]]++;
            int mx=0;
            for(int i=0;i<N;++i) if(bz[i]==1) mx=i;
            if(Flip(u,y)==mx) {
                ans[u]=ans[y]=mx;
                ans[x]=ans[z]=A; 
                cerr<<"2\n";
            }  
            else {
                ans[u]=ans[z]=mx;
                ans[x]=ans[y]=A;
                cerr<<"3\n";
            }
        }
    }
    else {
        int u=-1,v=-1;
        for(int i=0;i<2*N;++i) {
            if(i!=x && i!=y && !ok[i]) {
                ans[i]=Flip(x,i);
                if(ans[i]==A) {
                    if(u==-1) u=i;
                    else v=i;
                }
            }
        }
        if(u!=-1 && v!=-1) {
            for(int i=0;i<2*N;++i) bz[ans[i]]=1;
            int mx=0;
            for(int i=0;i<N;++i) if(!bz[i]) mx=i;
            if(Flip(u,v)!=A) ans[u]=ans[v]=mx,ans[x]=ans[y]=A,cerr<<"4\n";
            else if(Flip(u,y)==A) ans[x]=ans[u]=A,ans[y]=ans[v]=mx,cerr<<"5\n";
            else ans[x]=ans[v]=A,ans[y]=ans[u]=mx,cerr<<"6\n";
        }
        else if(u!=-1) {
            for(int i=0;i<2*N;++i) bz[ans[i]]++;
            int mx=0;
            for(int i=0;i<N;++i) if(i!=A && bz[i]==1) mx=i;
            ans[x]=mx,ans[u]=ans[y]=A;
            cerr<<"7\n";
        }
        else {
            ans[x]=ans[y]=A;
            cerr<<"8\n";
        }
    }
    for(int i=0;i<2*N;++i) cerr<<ans[i]<<' ';
    cout<<'\n';
    for(int i=0;i<N;++i) {
        for(int j=0;j<2*N;++j) if(ans[j]==i) {
            for(int k=j+1;k<2*N;++k) if(ans[k]==i) {
                Answer(j,k,i);
                break;
            }
            break;
        }
    }
}
```
