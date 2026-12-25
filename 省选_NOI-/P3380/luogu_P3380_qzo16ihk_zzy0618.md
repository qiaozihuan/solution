## 树状数组套树状数组

写一发树状数组套树状数组的题解。

我们可以使用二维树状数组对于一个矩阵进行单点加，区间求值，结点 $(x,y)$ 维护的是 $\sum_{i=x-\operatorname{lowbit}(x)+1}^x\sum_{j=y-\operatorname{lowbit}(y)+1}^ya_{i,j}$，使用一些科技可以做到区间加，区间求和。其实这本质上就是树套树，但是只能应对 $10^3$ 的范围，原因是会爆空间。

不妨大胆一些，我们外层树状数组正常做，内层树状数组我们用 `unordered_map`，做到一个类似的动态开点，空间的就问题解决了。

我们可以以此写出一个能应对 $10^5$ 级别的树状数组树套树状数组的基本操作（单点加，区间和）。

```cpp
struct TR{
    unordered_map<int,int>c;
    void add(int x,int y){
        while(x<=m)c[x]+=y,x+=x&-x;
    }int ask(int x){
        int k=0;
        while(x)k+=(c.count(x)?c[x]:0),x-=x&-x;
        return k;
    }
}t[N];
void add(int x,int y,int z){
    while(x<=n)t[x].add(y,z),x+=x&-x;
}int ask(int x,int y){
    int k=0;
    while(x)k+=t[x].ask(y),x-=x&-x;
    return k;
}
```

复杂度是 $O(\log^2n)$，但是有不小的常数。

### 预处理

离散化一下是需要的。

### 操作一

相当于求 $[l,r]$ 中 $[1,k-1]$ 数字的数量，是一个简单的二维数点，直接调用 `ask` 即可。

```cpp
int find_rk(int l,int r,int k){
    return ask(r,k-1)-ask(l-1,k-1)+1;
}
```

### 操作二

挺令人头疼的一个操作。

暴力做的话，二分答案，求出其排名，复杂度高达 $O(\log^3n)$，加上 `unordered_map` 的常数根本无法通过。

让我们先考虑一维的情况，我们要在值域树状数组上查询全局第 $k$ 大，直接二分后求值判断是 $O(\log^2n)$ 的。考虑倍增，假设我们已经确定了一个答案的前 $i+1$ 位 $p$，我们要确定第 $i$ 位的答案，即判断 $p+\sum_{j=p+1}^{p+2^i}a_j$ 与 $k$ 的关系，其中 $a_j$ 为数字 $j$ 出现的次数。可以发现树状数组上的结点 $p+2^i$ 维护的正是这个信息，然后就可以 $O(1)$ 获得答案。

回到二维，我们将区间 $[l,r]$ 询问涉及到的树状数组先抠出来，注意有的系数是 $1$，有的系数是 $-1$，这个数量是 $O(\log n)$ 级别的。然后再加一个 $O(\log n)$ 的倍增，总复杂度 $O(\log^2n)$。

```cpp
int find_num(int l,int r,int k){
    tmp[0]=tem[0]=0;
    for(int x=r;x;x-=x&-x)tmp[++tmp[0]]=x;
    for(int x=l-1;x;x-=x&-x)tem[++tem[0]]=x;
    int ans=0,p=0;
    for(int i=18;i>=0;--i){
        int np=p+(1<<i),sum=0;
        if(np<=len){
            for(int j=1;j<=tmp[0];++j)
                sum+=t[tmp[j]].get(np);
            for(int j=1;j<=tem[0];++j)
                sum-=t[tem[j]].get(np);
            if(sum<k)k-=sum,p=np;
        }
    }return p+1;
}
```

### 操作三

就是上面的单点加，先把原来的贡献减掉，再把新数加上。

### 操作四、五

$x$ 前驱相当于排名为 $rk_x-1$ 的数，后继的排名等于 $rk_{x+1}$，注意两个 $1$ 的位置，利用操作一、二的函数便可以写出。

```cpp
int find_pri(int l,int r,int k){
	int rk=find_rk(l,r,k)-1;
	if(rk==0)return 0;
	return find_num(l,r,rk);
}int find_nxt(int l,int r,int k){
	if(k==len)return len+1;
	int rk=find_rk(l,r,k+1);
	if(rk==r-l+2)return len+1;
	return find_num(l,r,rk);
}
```

## 代码实现一

虽然理论复杂度 $O(n\log^2n)$，但是多了一个 `unordered_map`，空间常数与时间常数都很大，最慢到达了 $1.8$ 秒。

```cpp
#include<bits/stdc++.h>
#define lb lower_bound
using namespace std;
const int N=5e4+5,INF=2147483647;
int n,m,len,a[N],lsh[N*2];
int tmp[N],tem[N];
struct ques{int a,b,c,d;}q[N];
struct TR{
    unordered_map<int,int>c;
    void add(int x,int y){while(x<=len)c[x]+=y,x+=x&-x;}
    int ask(int x){int k=0;while(x)k+=(c.count(x)?c[x]:0),x-=x&-x;return k;}
    int get(int x){return c.count(x)?c[x]:0;}
}t[N];
void add(int x,int y){int X=x;while(x<=n)t[x].add(a[X],y),x+=x&-x;}
int ask(int x,int y){int k=0;while(x)k+=t[x].ask(y),x-=x&-x;return k;}
int find_rk(int l,int r,int k){
    return ask(r,k-1)-ask(l-1,k-1)+1;
}int find_num(int l,int r,int k){
    tmp[0]=tem[0]=0;
    for(int x=r;x;x-=x&-x)tmp[++tmp[0]]=x;
    for(int x=l-1;x;x-=x&-x)tem[++tem[0]]=x;
    int ans=0,p=0;
    for(int i=18;i>=0;--i){
        int np=p+(1<<i),sum=0;
        if(np<=len){
            for(int j=1;j<=tmp[0];++j)
                sum+=t[tmp[j]].get(np);
            for(int j=1;j<=tem[0];++j)
                sum-=t[tem[j]].get(np);
            if(sum<k)k-=sum,p=np;
        }
    }return p+1;
}int find_pri(int l,int r,int k){
	int rk=find_rk(l,r,k)-1;
	if(rk==0)return 0;
	return find_num(l,r,rk);
}int find_nxt(int l,int r,int k){
	if(k==len)return len+1;
	int rk=find_rk(l,r,k+1);
	if(rk==r-l+2)return len+1;
	return find_num(l,r,rk);
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
	for(int i=1;i<=n;++i)
		cin>>a[i],lsh[++len]=a[i];
	for(int i=1;i<=m;++i){
		cin>>q[i].a>>q[i].b>>q[i].c;
		if(q[i].a!=3)cin>>q[i].d;
		else lsh[++len]=q[i].c;
		if(q[i].a==4||q[i].a==5)lsh[++len]=q[i].d;
	}sort(lsh+1,lsh+len+1);
    len=unique(lsh+1,lsh+len+1)-lsh-1;
	for(int i=1;i<=n;++i)
		a[i]=lb(lsh+1,lsh+len+1,a[i])-lsh,add(i,1);
    lsh[0]=-INF,lsh[len+1]=INF;
    for(int i=1;i<=m;++i){
		if(q[i].a==1){
			q[i].d=lb(lsh+1,lsh+len+1,q[i].d)-lsh;
			cout<<find_rk(q[i].b,q[i].c,q[i].d)<<'\n';
		}if(q[i].a==2){
            cout<<lsh[find_num(q[i].b,q[i].c,q[i].d)]<<'\n';
		}if(q[i].a==3){
			add(q[i].b,-1);
			a[q[i].b]=lb(lsh+1,lsh+len+1,q[i].c)-lsh;
			add(q[i].b,1);
		}if(q[i].a==4){
			q[i].d=lb(lsh+1,lsh+len+1,q[i].d)-lsh;
			cout<<lsh[find_pri(q[i].b,q[i].c,q[i].d)]<<'\n';
		}if(q[i].a==5){
			q[i].d=lb(lsh+1,lsh+len+1,q[i].d)-lsh;
			cout<<lsh[find_nxt(q[i].b,q[i].c,q[i].d)]<<'\n';
		}
	}
    return 0;
}
```



## 代码实现二

优化一下。

我们并不需要真的开那么多的 `unordered_map`，我们只要做到访问一个二元组 $(x,y)$，与其这样，不如手写一个对于全局的哈希表二元组 $(x,y)$ 的哈希值为 $(x\times10^5+y)\bmod H$。然后并不需要那个结构体，只需要两层循环就可以解决问题。

这一版代码直接比上面的快了一倍多，最慢只有 $872$ 毫秒。

```cpp
#include<bits/stdc++.h>
#define lb lower_bound
using namespace std;
const int N=5e4+5,H=1e7+19,M=2e7,INF=2147483647;
struct Hash{
    int head[H],tot;
    int nxt[M],st[M][2],val[M];
    void insert(int x,int y,int v){
        int z=(1ll*x*100000+y)%H;
        for(int i=head[z];i;i=nxt[i])
            if(st[i][0]==x&&st[i][1]==y)
                return val[i]+=v,void();
        val[++tot]=v;
		st[tot][0]=x;st[tot][1]=y;
        nxt[tot]=head[z],head[z]=tot;
    }int find(int x,int y){
		int z=(1ll*x*100000+y)%H;
		for(int i=head[z];i;i=nxt[i])
            if(st[i][0]==x&&st[i][1]==y)
                return val[i];
		return 0;
	}
}c;
int n,m,len,a[N],lsh[N*2];
int tmp[60],tem[60];
struct ques{int a,b,c,d;}q[N];
void add(int x,int y){
	for(int i=x;i<=n;i+=i&-i)
		for(int j=a[x];j<=len;j+=j&-j)
			c.insert(i,j,y);
}int ask(int x,int y){
	int k=0;
	for(int i=x;i;i-=i&-i)
		for(int j=y;j;j-=j&-j)
			k+=c.find(i,j);
	return k;
}int find_rk(int l,int r,int k){
    return ask(r,k-1)-ask(l-1,k-1)+1;
}int find_num(int l,int r,int k){
    tmp[0]=tem[0]=0;
    for(int x=r;x;x-=x&-x)tmp[++tmp[0]]=x;
    for(int x=l-1;x;x-=x&-x)tem[++tem[0]]=x;
    int ans=0,p=0;
    for(int i=18;i>=0;--i){
        int np=p+(1<<i),sum=0;
        if(np<=len){
            for(int j=1;j<=tmp[0];++j)
                sum+=c.find(tmp[j],np);
            for(int j=1;j<=tem[0];++j)
                sum-=c.find(tem[j],np);
            if(sum<k)k-=sum,p=np;
        }
    }return p+1;
}int find_pri(int l,int r,int k){
	int rk=find_rk(l,r,k)-1;
	if(rk==0)return 0;
	return find_num(l,r,rk);
}int find_nxt(int l,int r,int k){
	if(k==len)return len+1;
	int rk=find_rk(l,r,k+1);
	if(rk==r-l+2)return len+1;
	return find_num(l,r,rk);
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
	for(int i=1;i<=n;++i)
		cin>>a[i],lsh[++len]=a[i];
	for(int i=1;i<=m;++i){
		cin>>q[i].a>>q[i].b>>q[i].c;
		if(q[i].a!=3)cin>>q[i].d;
		else lsh[++len]=q[i].c;
		if(q[i].a==4||q[i].a==5)lsh[++len]=q[i].d;
	}sort(lsh+1,lsh+len+1);
    len=unique(lsh+1,lsh+len+1)-lsh-1;
	for(int i=1;i<=n;++i)
		a[i]=lb(lsh+1,lsh+len+1,a[i])-lsh,add(i,1);
    lsh[0]=-INF,lsh[len+1]=INF;
    for(int i=1;i<=m;++i){
		if(q[i].a==1){
			q[i].d=lb(lsh+1,lsh+len+1,q[i].d)-lsh;
			cout<<find_rk(q[i].b,q[i].c,q[i].d)<<'\n';
		}if(q[i].a==2){
            cout<<lsh[find_num(q[i].b,q[i].c,q[i].d)]<<'\n';
		}if(q[i].a==3){
			add(q[i].b,-1);
			a[q[i].b]=lb(lsh+1,lsh+len+1,q[i].c)-lsh;
			add(q[i].b,1);
		}if(q[i].a==4){
			q[i].d=lb(lsh+1,lsh+len+1,q[i].d)-lsh;
			cout<<lsh[find_pri(q[i].b,q[i].c,q[i].d)]<<'\n';
		}if(q[i].a==5){
			q[i].d=lb(lsh+1,lsh+len+1,q[i].d)-lsh;
			cout<<lsh[find_nxt(q[i].b,q[i].c,q[i].d)]<<'\n';
		}
	}
    return 0;
}
```

## 总结

树状数组理论常数要优于线段树，但是不可避免的哈希表使得树状数组套树状数组跑得没有树状数组套线段树快，空间其实并没有好到哪里，不过除了操作二其他代码复杂度要小很多（在不刻意精简代码的情况下 3.2KB 优化到了 2.6KB）。
