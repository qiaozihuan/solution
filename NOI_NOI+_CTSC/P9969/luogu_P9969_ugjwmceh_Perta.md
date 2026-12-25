一些乱搞。

后文将操作简称为 ``创造``，``合并``，``平移``。

设置阈值 $k$，将极长全 1 子串提出来并将其划分为若干个长为 $k$ 的子串与 $0\sim1$ 个长度小于 $k$ 的子串。

设 $l_i$ 表示 $i$ 在原串中的位置。对于划分出的子串集合 $S$，设 $T_i=\{l_{x_i}\vert x\in S\}$。将 $T_k$ 中的元素创造出来后合并，再平移到 $T_{k-1}$，若平移后没有对应的元素，再使用创造操作然后合并即可，一直进行到 $T_1$。

也许有点抽象，举个例子。原串为 $1111111101$，令 $k=3$，则划分的串有 $\color{red}{1}\color{orange}{1}\color{pink}{1},\color{red}{1}\color{orange}{1}\color{pink}{1},\color{red}{1}\color{orange}{1},\color{red}{1}$，其中 $\color{red}{1}$ 在 $T_1$ 中，$\color{orange}{1}$ 在 $T_2$ 中，$\color{pink}{1}$ 在 $T_3$ 中。对于 $T_3$，先创造出两个 $\color{pink}{1}$ 并将其合并到同一个集合中，通过平移操作得到两个 $\color{orange}{1}$。由于 $\lvert T_2\rvert=3$，还需要再创造出一个 $\color{orange}{1}$，并将其与之前两个 $\color{orange}{1}$ 的集合合并。之后平移到 $T_1$ 同理。

之后把所有 $T$ 合并起来即可。

合并均使用启发式。不是很会算操作数，设置 $k$ 在 $3$ 到 $300$ 左右都能通过此题。遇到 ``10101010...`` 的数据会被卡到 $4.7\times10^6$ 次操作多一点。

~~~c++
#include<bits/stdc++.h>
using namespace std;
int stk[10],tp;
inline void write(int x)
{
    if(!x) return putchar('0'),void();
    tp=0;
    while(x) stk[++tp]=x%10,x/=10;
    while(tp) putchar(stk[tp--]^48);
}
const int N=5e5+10,Q=1e6+10;
struct ok{
    int op,x,y;
}ans[Q];
struct node{
    int l,len;
    bool operator <(const node &A) const{return len>A.len;}
};
int n,k=20,st;
char a[N];
vector<int>ned[N];
priority_queue<node>q1,q2;
void add(int l,int r) {ned[k-r+l].push_back(l);}
int main()
{
    scanf("%d%s",&n,a+1);
    for(int i=1,t;i<=n;i=t)
    {
        if(a[i]=='0') {t=i+1;continue;}
        t=i;
        while(a[t]=='1') ++t;
        for(int r=i;r<t;r+=k) add(r,min(r+k,t)-1);
    }
    int Mn=0;
    for(int i=1;i<=k;i++)
        if(!ned[i].empty()) {Mn=i;break;}
    for(int i=Mn;i<=k;i++)
    {
        for(int x:ned[i])
            ans[++st]=(ok){1,x,0},q1.push((node){st,1});
        while((int)q1.size()>1)
        {
            node x=q1.top();q1.pop();
            node y=q1.top();q1.pop();
            ans[++st]=(ok){2,x.l,y.l};
            q1.push((node){st,x.len+y.len});
        }
        int L=q1.top().len;
        q2.push(q1.top());
        q1.pop();
        if(i<k) ans[st+1]=(ok){3,st,1},++st,q1.push((node){st,L});
    }
    while((int)q2.size()>1)
    {
        node x=q2.top();q2.pop();
        node y=q2.top();q2.pop();
        ans[++st]=(ok){2,x.l,y.l};
        q2.push((node){st,x.len+y.len});
    }
    write(st),putchar('\n');
    for(int i=1;i<=st;i++)
    {
        write(ans[i].op),putchar(' ');
        write(ans[i].x),putchar(' ');
        if(ans[i].op>1) write(ans[i].y);
        putchar('\n');
    }
    return 0;
}
~~~

亿点玄学，欢迎 hack。
