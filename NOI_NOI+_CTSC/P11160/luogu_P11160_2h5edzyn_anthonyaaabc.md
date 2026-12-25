~~感觉比 T4 简单，赛时 T4 做了 3 个小时没时间调了。~~

首先观察异或的 $\operatorname{lowbit}$ 的性质，如何让 $\operatorname{lowbit}$ 变的更大，由于异或操作的特点，显然是贪心的对低位进行匹配，使得异或的前几位尽量为 $0$ ，这样最低位就会尽量的高。很容易想到维护字典树，每次将元素从低位到高位插入字典树，查询的时候直接优先走可以匹配的位置，不能匹配的其实不用走，不能匹配相当于已经算出了答案。关键变成了第三个操作不是很常规。

对于非常奇怪的范围的修改操作，可以先观察修改范围具体在数据结构影响的是什么。由于限制是 $\operatorname{lowbit}(x\oplus y)\geq 2^k$，这相当于二进制的前 $ k - 1 $ 位都得匹配，修改形如一个字典树上的区间，字典树上是可以对下标区间加的，对于有 $1$ 的位置相当于交换子树，并且更新懒标记的进位，$0$ 的位置直接下传即可。关键在于前 $ k -1 $ 位的影响只对一部分有效，并非维护整区间，难以采用懒标记维护。我的解决办法是采用线段树分裂将区间先分裂出来，打上懒标记，再采用线段树合并将区间合并回去。由于合并的时候会把两个节点合成一个，均摊复杂度下是正确的。不知道有没有更简单的解决办法。复杂度为 $O(q \log V)$ 的。

代码:

```cpp
#include<bits/stdc++.h>
#define lson (t[u].ls)
#define rson (t[u].rs)
using namespace std;
typedef unsigned int uint;
const int N=500005;
int q;
struct seg
{
    int ls,rs,num;
}t[65*N];

int rt,p;
uint lz[65*N];
long long lowbit(long long x)
{
    if(x==0)return (1ll<<32);
    else return (x&(-x));
}
void push_up(int u,int now)
{
    if(now==32)return;
    t[u].num=t[lson].num+t[rson].num;
}

void push_down(int u)
{
    if(lz[u])
    {
        if((lz[u]&1))
        {
            swap(t[u].ls,t[u].rs);
            lz[rson]+=((lz[u]>>1));
            lz[lson]+=((lz[u]>>1)+uint(1));
        }
        else
        {
            lz[rson]+=(lz[u]>>1);
            lz[lson]+=(lz[u]>>1);
        }
        lz[0]=0;
        lz[u]=0;
    }
}
void insert(int &u,int now,uint x)
{
    if(u==0)
    {
        u=++p;
        t[u]=t[0];
    }
    if(now==32)
    {
        t[u].num++; 
        return;
        

    }
    push_down(u);
    if((x>>now)&1)
    {
        insert(rson,now+1,x);
    }
    else insert(lson,now+1,x);
    push_up(u,now);
}
void del(int &u,int now,uint x)
{
    if(u==0)
    {
        u=++p;
        t[u]=t[0];
    }
    if(now==32)
    {
        t[u].num--;
        return;
    }
    push_down(u);
    if((x>>now)&1)
    {
        del(rson,now+1,x);
    }
    else del(lson,now+1,x);
    push_up(u,now);
}
int merge(int x,int y,int now)
{
    if(x==0||y==0)return x|y;
    if(now==32)
    {
        t[x].num=t[x].num+t[y].num;
        push_up(x,32);
        return x;
    }
    push_down(x);
    push_down(y);
    t[x].ls=merge(t[x].ls,t[y].ls,now+1);
    t[x].rs=merge(t[x].rs,t[y].rs,now+1);
    push_up(x,now);
    return x;
}
void split(int &u,int &v,int now,int mx,uint x)
{
    if(v==0)return;
    
    if(now==mx)
    {
        u=v;
        v=0;
        return;
    }
    u=++p;
    t[u]=t[0];
    push_down(v);
    if((x>>now)&1)
    {
        split(t[u].rs,t[v].rs,now+1,mx,x);
    }
    else
    {
        split(t[u].ls,t[v].ls,now+1,mx,x);
    }
    push_up(u,now);
    push_up(v,now);
}
long long find(int &u,int now,uint x)
{
    if(now==32)
    {
        return lowbit(0);

    }
    push_down(u);
    if((x>>now)&1)
    {
        if(t[rson].num>0)
        {
            return find(rson,now+1,x);
        }
        else return (1ll<<now);
    }
    else
    {
        if(t[lson].num>0)
        {
            return find(lson,now+1,x);
        }
        else return (1ll<<now);
    }
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    p=0;
    t[0]={0,0,0};
    cin>>q;
    while(q--)
    {
        int opt;
        cin>>opt;
        if(opt==1)
        {
            uint x;
            cin>>x;
            insert(rt,0,x);
        }
        else if(opt==2)
        {
            uint x;
            cin>>x;
            del(rt,0,x); 
        }
        else if(opt==3)
        {
            uint x;
            cin>>x;
            int k;
            cin>>k;
            x=x&((1ll<<k)-1);
            uint v;
            cin>>v;
            int rtt=0;
            
            split(rtt,rt,0,k,x);
            lz[rtt]+=v;
            rt=merge(rt,rtt,0);
            
        }
        else
        {
            uint x;
            cin>>x;
            cout<<find(rt,0,x)<<'\n';
        }
    }
}
```
