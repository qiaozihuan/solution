~~我真的是贤搓这道题搓了半天。~~

先感谢一下 DDOSvoid 的题解对我的帮助。

# 题意：

给定一个长度为 $N$ 的数列，数列中的第 $i$ 个数存在存在三个参数 $v_i,a_i,b_i$，在每一个时刻每一个数的 $v_i$ 会增加上 $a_i\times b_i$。

你需要支持四种操作：

- 查询在第 $t$ 时刻的 $\sum\limits_{i=l}^rv_i$。

- 在第 $t$ 时刻将 $\forall_i\in [l,r],a_i=a_i+z$。

- 在第 $t$ 时刻将 $\forall_i\in [l,r],b_i=b_i+z$。

- 在第 $t$ 时刻将 $\forall_i\in [l,r],v_i=v_i+z$。

你需要输出每一个操作一的答案。

# 思路：

假设没有修改操作，那么我们操作一的答案只需要统计一个 $\sum v$ 就好了，可以用线段数简单实现。

考虑每一个修改：

- 操作二 与 操作三：

	因为每一时刻 $v_i$ 会加上当前时刻的 $a_i\times b_i$，但是我们的 $a_i$ 与 $b_i$ 都会在途中进行修改，所以这个答案的统计是分段的，并且会随着时间的增长而不定增长，如果尝试暴力跑每一个段统计答案，时间是一定不允许通过的。
    
	可以考虑如何把 $a_i$ 或者 $b_i$ 的增长换一个形式，看到题目数据保证 $t$ 是单调递增的，说明我们可以不用去维护修改之前的答案。考虑用对于叶子节点的 $a_i$ 的一次增长举例，设当前时间为 $t'$，修改时间为 $t$： 
    $$ans=v_i+(a_i+z)\times b_i\times(t'-t+1)+a_i\times b_i\times (t-1)$$
	这个式子我们可以考虑将其变形为：
    $$ans=v_i+(a_i+z)\times b_i\times t'-z\times b_i \times (t-1)$$
    
    我们可以神奇的发现后面的 $z\times b_i \times (t-1)$ 是一个可以在修改当时算出来的定值，且对于 $b_i$ 的每次修改同理，我们可以将每一次对于 $a_i$的修改视为直接修改再将 $v_i=v_i-z\times b_i \times t$、将 $b_i$ 的修改视为直接修改再将 $v_i=v_i-z\times a_i\times t$。
    
    当然，这是对于叶子节点的修改，如果是整段的话我们需要知道 $\sum a$ 和 $\sum b$。
    
    对于懒标记的下放，我们可以考虑记录一下增加量与儿子节点需要减去的总值。
    
- 操作四：

	因为是直接修改 $\forall_i\in[l,r],v_i$  的值，所以正常线段数维护直接加减就好了。
    
- 操作一：

	如上操作二与操作三所述，我们需要查询 $\sum\limits_{i=l}^r a_i\times b_i+ \sum\limits_{i=l}^rv_i$，方便统计，我们可以再维护一个 $\sum\limits a\times b$，这是好实现的。
    
记得取模哦。

# Code：

```cpp
#include<bits/stdc++.h>
#define mod 100000007
#define mid(lef,rig) (lef+rig>>1)
using namespace std;
long long v[200010],a[200010],b[200010];
int n,q,op;
long long t,x,y,z;
struct edge{
    int lef,rig;
    long long suma,sumb,sumv,sumab;//sum
    long long lz1a,lz1b,lz1v;//记录下放值
    long long lz2a,lz2b;//记录增加量
}tr[1000010];
inline void update(int id){
    tr[id].suma=(tr[id<<1].suma+tr[id<<1|1].suma)%mod;
    tr[id].sumb=(tr[id<<1].sumb+tr[id<<1|1].sumb)%mod;
    tr[id].sumv=(tr[id<<1].sumv+tr[id<<1|1].sumv)%mod;
    tr[id].sumab=(tr[id<<1].sumab+tr[id<<1|1].sumab)%mod;
}
inline void build(int id,int lef,int rig){
    tr[id].lef=lef;
    tr[id].rig=rig;
    if(lef==rig){
        tr[id].suma=a[lef];
        tr[id].sumb=b[lef];
        tr[id].sumv=v[lef];
        tr[id].sumab=1ll*a[lef]*b[lef]%mod;
        return;
    }
    build(id<<1,lef,mid(lef,rig));
    build(id<<1|1,mid(lef,rig)+1,rig);
    update(id);
}
#define ls(rt) (rt<<1)
#define rs(rt) (rt<<1|1)
inline void pushdown(int id){
    tr[ls(id)].sumv=(tr[ls(id)].sumv-tr[id].lz1a*tr[ls(id)].sumb-tr[id].lz1b*tr[ls(id)].suma+tr[id].lz1v*(mid(tr[id].lef,tr[id].rig)-tr[id].lef+1))%mod;
    tr[rs(id)].sumv=(tr[rs(id)].sumv-tr[id].lz1a*tr[rs(id)].sumb-tr[id].lz1b*tr[rs(id)].suma+tr[id].lz1v*(tr[id].rig-mid(tr[id].lef,tr[id].rig)))%mod;
    
    tr[ls(id)].sumab=(tr[ls(id)].sumab+tr[id].lz2a*tr[id].lz2b%mod*(mid(tr[id].lef,tr[id].rig)-tr[id].lef+1)%mod+tr[id].lz2a*tr[ls(id)].sumb+tr[id].lz2b*tr[ls(id)].suma)%mod;
    tr[rs(id)].sumab=(tr[rs(id)].sumab+tr[id].lz2a*tr[id].lz2b%mod*(tr[id].rig-mid(tr[id].lef,tr[id].rig))%mod+tr[id].lz2a*tr[rs(id)].sumb+tr[id].lz2b*tr[rs(id)].suma)%mod;
    
    tr[ls(id)].suma=(tr[ls(id)].suma+tr[id].lz2a*(mid(tr[id].lef,tr[id].rig)-tr[id].lef+1))%mod;
    tr[rs(id)].suma=(tr[rs(id)].suma+tr[id].lz2a*(tr[id].rig-mid(tr[id].lef,tr[id].rig)))%mod;
    
    tr[ls(id)].sumb=(tr[ls(id)].sumb+tr[id].lz2b*(mid(tr[id].lef,tr[id].rig)-tr[id].lef+1))%mod;
    tr[rs(id)].sumb=(tr[rs(id)].sumb+tr[id].lz2b*(tr[id].rig-mid(tr[id].lef,tr[id].rig)))%mod;
    
    tr[ls(id)].lz1v=(tr[ls(id)].lz1v+tr[id].lz1v-tr[ls(id)].lz2a*tr[id].lz1b-tr[ls(id)].lz2b*tr[id].lz1a)%mod;
    tr[rs(id)].lz1v=(tr[rs(id)].lz1v+tr[id].lz1v-tr[rs(id)].lz2a*tr[id].lz1b-tr[rs(id)].lz2b*tr[id].lz1a)%mod;

    tr[ls(id)].lz1a=(tr[ls(id)].lz1a+tr[id].lz1a)%mod;
    tr[rs(id)].lz1a=(tr[rs(id)].lz1a+tr[id].lz1a)%mod;
    
    tr[ls(id)].lz1b=(tr[ls(id)].lz1b+tr[id].lz1b)%mod;
    tr[rs(id)].lz1b=(tr[rs(id)].lz1b+tr[id].lz1b)%mod;
    
    tr[ls(id)].lz2a=(tr[ls(id)].lz2a+tr[id].lz2a)%mod;
    tr[rs(id)].lz2a=(tr[rs(id)].lz2a+tr[id].lz2a)%mod;
    
    tr[ls(id)].lz2b=(tr[ls(id)].lz2b+tr[id].lz2b)%mod;
    tr[rs(id)].lz2b=(tr[rs(id)].lz2b+tr[id].lz2b)%mod;
    
    tr[id].lz1a=tr[id].lz1b=tr[id].lz1v=tr[id].lz2a=tr[id].lz2b=0;
}
#undef ls
#undef rs
inline void fixa(int id,long long fixnum,long long time){
    tr[id].sumv=(tr[id].sumv-1ll*tr[id].sumb*fixnum%mod*time%mod)%mod;
    tr[id].suma=(tr[id].suma+1ll*fixnum*(tr[id].rig-tr[id].lef+1))%mod;
    tr[id].sumab=(tr[id].sumab+1ll*tr[id].sumb*fixnum)%mod;
    tr[id].lz1a=(tr[id].lz1a+1ll*fixnum*time)%mod;
    tr[id].lz1v=(tr[id].lz1v-1ll*tr[id].lz2b*fixnum%mod*time)%mod;
    tr[id].lz2a=(tr[id].lz2a+fixnum)%mod;
}
inline void fixb(int id,long long fixnum,long long time){
	tr[id].sumv=(tr[id].sumv-1ll*tr[id].suma*fixnum%mod*time%mod)%mod;
	tr[id].sumb=(tr[id].sumb+1ll*fixnum*(tr[id].rig-tr[id].lef+1))%mod;
	tr[id].sumab=(tr[id].sumab+1ll*tr[id].suma*fixnum)%mod;
	tr[id].lz1b=(tr[id].lz1b+1ll*fixnum*time)%mod;
	tr[id].lz1v=(tr[id].lz1v-1ll*tr[id].lz2a*fixnum%mod*time)%mod;
	tr[id].lz2b=(tr[id].lz2b+fixnum)%mod;
}
inline void fixv(int id,long long fixnum){
	tr[id].sumv=(tr[id].sumv+1ll*fixnum*(tr[id].rig-tr[id].lef+1))%mod;
	tr[id].lz1v=(tr[id].lz1v+fixnum)%mod;
}
inline void modifya(int id,int lef,int rig,long long fixnum,long long time){
    if(tr[id].lef>rig||tr[id].rig<lef)return;
    if(tr[id].lef>=lef&&tr[id].rig<=rig){
        fixa(id,fixnum,time);
        return;
    }
    pushdown(id);
    modifya(id<<1,lef,rig,fixnum,time);
    modifya(id<<1|1,lef,rig,fixnum,time);
    update(id);
}
inline void modifyb(int id,int lef,int rig,long long fixnum,long long time){
    if(tr[id].lef>rig||tr[id].rig<lef)return;
    if(tr[id].lef>=lef&&tr[id].rig<=rig){
    	fixb(id,fixnum,time);
    	return;
    }
    pushdown(id);
    modifyb(id<<1,lef,rig,fixnum,time);
    modifyb(id<<1|1,lef,rig,fixnum,time);
    update(id);
}
inline void modifyv(int id,int lef,int rig,long long fixnum){
    if(tr[id].lef>rig||tr[id].rig<lef)return;
    if(tr[id].lef>=lef&&tr[id].rig<=rig){
    	fixv(id,fixnum);
    	return;
    }
    pushdown(id);
    modifyv(id<<1,lef,rig,fixnum);
    modifyv(id<<1|1,lef,rig,fixnum);
    update(id);
}
inline long long query(int id,int lef,int rig,long long time){
	if(tr[id].lef>rig||tr[id].rig<lef)return 0;
	if(tr[id].lef>=lef&&tr[id].rig<=rig)return (tr[id].sumv+tr[id].sumab*time%mod)%mod;
	pushdown(id);
	return (query(id<<1,lef,rig,time)+query(id<<1|1,lef,rig,time))%mod;
}
int main(){
    cin>>n>>q;
    for(int i=1;i<=n;i++){
    	cin>>v[i]>>a[i]>>b[i];
    }
    build(1,1,n);
    while(q--){
        cin>>op;
        if(op==1){
            cin>>t>>x>>y;
            cout<<(query(1,x,y,t)%mod+mod)%mod<<endl;
        }
        else if(op==2){
            cin>>t>>x>>y>>z;
            z=(z%mod+mod)%mod;
            modifya(1,x,y,z,t);
        }
        else if(op==3){
            cin>>t>>x>>y>>z;
            z=(z%mod+mod)%mod;
            modifyb(1,x,y,z,t);
        }
        else if(op==4){
            cin>>t>>x>>y>>z;
            z=(z%mod+mod)%mod;
            modifyv(1,x,y,z);
        }
    }
}
```
