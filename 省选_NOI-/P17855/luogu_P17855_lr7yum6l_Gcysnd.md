够魔怔的，C++14 难以通过，丧心病狂卡常不是超时就是爆空间，果断换成 C++23 碾过去了。

同时警示参考该题解的读者，如果你使用的同种做法，注意卡常或者切换编译选项。

本题解定义：

- 某个点 $p$ 的父亲节点编号为 $fa_p$。
- 森林中某个点 $p$ 所在树的根节点为 $root_p$

---

题意简述一下，就是给你一颗点有点权的森林，让你维护两种操作：

- 把某个点 $p$ 到根节点的路径上的点权加入优先队列 $S$。即在优先队列 $S$ 中插入 $a_p,a_{fa_p},a_{fa_{fa_p}},\dots,a_{root_p}$。
- 取出优先队列 $S$ 中的最大值（堆顶），然后弹出。若优先队列空，报告 $0$。

不难想到每次操作在树上暴力跳，直接开堆维护 $S$，时间复杂度大概是 $O(nm \log (nm))$ 的，显然不可行。

思考一下瓶颈在哪，显然瓶颈在于每次操作 $1$ 都会往 $S$ 中插入 $O(m)$ 个点权，最坏情况下总共 $O(nm)$ 个点权在 $S$ 中。但是我们只会用到其中的 $O(n)$ 个，因为操作 $2$ 最多进行 $n$ 次。

我们观察到操作 $1$ 向 $S$ 中插入点权 $a_p,a_{fa_p},a_{fa_{fa_p}},\dots,a_{root_p}$ 时，这些点权只有可能被操作 $2$ 一个接一个地删除，也就是每个操作 $1$ 是相互独立的，因此按照操作 $1$ 将点权分为若干路径组，每组之间相互独立。这样操作 $2$ 就是在这些组里面找全局最大值。

由于每次操作 $1$ 都是在树上加入一条从 $p$ 到根节点的链，因此我们可以用一个区间 $[l,r)$ 表示一组：

- $[l,r)$ 表示包括节点 $l$，一直到节点 $r$ 的子节点的一条树上链。满足 $r$ 是 $l$ 的祖先。特别地，我们可以开一个超级源点 $0$，记某个节点 $p$ 到该树根节点的路径为 $[p,0)$。
- 对于一次操作 $2$，只会影响一个组。被影响的这个组 $[l,r)$ 中的节点 $u$ 被输出并删除，则这个组分裂为 $[l,u)\cup[fa_u,r)$。

一次操作 $1$ 产生一个组，一次操作 $2$ 至多使得总组数增加 $1$，因此全局总组数是 $O(n)$ 的。

但是，查询所有组并暴力找最大值然后断开，复杂度是 $O(n^2m)$ 的，比之前更劣。

不难想到每个组缓存自己的最大值，这样子复杂度就是 $O(n^2+nm)$ 的了，实在是好了很多，但也好不到哪里去。

然后我们返璞归真一下，重新开一个优先队列，往里面插入我们缓存的最大值，这样就可以 $O(\log n)$ 求出哪组最大并删掉，修改后 $O(\log m)$ 插回去。现在的瓶颈就在于如何快速求出新段的最大值。

不难想到树上倍增或者树剖，这题就做完了。时间复杂度 $O((m+n)\log m)$。

---

然后你就发现这题是 $1$ 秒和 $200$ 兆的地狱时空限制，所以我们设一个阈值，树深大于这个阈值说明倍增爆空间，换树剖；否则用倍增省时间。

然后还是过不了，差个十多毫秒这样子，改用 C++23 即可。记得数组换指针和位运算卡常大法。

---

但是太菜了咋办，只会口胡不会做，没事咱换种人傻常数大且力大砖飞的做法。

对于每一组，我们记录一个变量 $used$ 表示这一组已经弹出了多少最大值。这样子每一次操作 $2$ 查的就是每个组里第 $used+1$ 大值的最大值。这点可以用主席树和上文所述的优先队列。

但是常数太大，所以改用多叉版本的线段树，顺便把点信息压缩一下就可以极限卡过。

这里提供主席树版本的代码。

:::info[AC Code]

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
using namespace std;



char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int rd()
{
	int x=0,f=1;
	char ch=nc();
	while(ch<48||ch>57)
	{
		if(ch=='-')
			f=-1;
		ch=nc();
	}
	while(ch>=48&&ch<=57)
		x=x*10+ch-48,ch=nc();
	return x*f;
}



const int MAXM=1e6+5;
int fa[MAXM],mx[MAXM];
ull *va,*vb;
int tot,h,pw,nb;
int *hv,*hi,hs;
int gc(int x,int c){
    if(c==0) return (int)(va[x]&0xFFFFFFULL);
    if(c==1) return (int)((va[x]>>24)&0xFFFFFFULL);
    if(c==2) return (int)(((va[x]>>48)&0xFFFFULL)|((vb[x]&0xFFULL)<<16));
    return (int)((vb[x]>>8)&0xFFFFFFULL);
}
void sc(int x,int c,int v){
    if(c==0){
        va[x]=(va[x]&~0xFFFFFFULL)|(ull)v;
    }else if(c==1){
        va[x]=(va[x]&~(0xFFFFFFULL<<24))|((ull)v<<24);
    }else if(c==2){
        va[x]=(va[x]&~(0xFFFFULL<<48))|((ull)(v&0xFFFF)<<48);
        vb[x]=(vb[x]&~0xFFULL)|((ull)(v>>16)&0xFFULL);
    }else{
        vb[x]=(vb[x]&~(0xFFFFFFULL<<8))|((ull)v<<8);
    }
}
int ic(int x){
    return (int)((vb[x]>>32)&0xFFFFFULL);
}
int bc(int x){
    return (int)((vb[x]>>20)&0xFFFFFULL);
}
int up(int prev,int l,int r,int block,int off){
    tot++;
    int cur=tot;
    va[cur]=va[prev];
    vb[cur]=vb[prev];
    if(r-l==1){
        if(off==0) va[cur]+=1ULL;
        else if(off==1) va[cur]+=(1ULL<<20);
        else if(off==2) va[cur]+=(1ULL<<40);
        else vb[cur]+=1ULL;
        vb[cur]+=(1ULL<<20);
        return cur;
    }
    int len=(r-l)>>2;
    int c=(block-l)/len;
    int oldChild=gc(prev,c);
    int newChild=up(oldChild,l+c*len,l+(c+1)*len,block,off);
    sc(cur,c,newChild);
    vb[cur]+=(1ULL<<32);
    return cur;
}
int kth(int root,int k){
    int node=root;
    int l=0,r=pw;
    while(r-l>1){
        int len=(r-l)>>2;
        for(int c=3;c>=0;c--){
            int ch=gc(node,c);
            if(!ch) continue;
            int cnt=(len==1)?bc(ch):ic(ch);
            if(k>cnt){
                k-=cnt;
            }else{
                node=ch;
                l+=c*len;
                r=l+len;
                break;
            }
        }
    }
    ull a=va[node],b=vb[node];
    int c3=(int)(b&0xFFFFFULL);
    if(k<=c3) return (l<<2)+4;
    k-=c3;
    int c2=(int)((a>>40)&0xFFFFFULL);
    if(k<=c2) return (l<<2)+3;
    k-=c2;
    int c1=(int)((a>>20)&0xFFFFFULL);
    if(k<=c1) return (l<<2)+2;
    return (l<<2)+1;
}
int pl(int root){
    return (h==0)?bc(root):ic(root);
}
void hp(int v,int id){
    hs++;
    int i=hs;
    while(i>1){
        int p=i>>1;
        if(hv[p]>=v) break;
        hv[i]=hv[p];
        hi[i]=hi[p];
        i=p;
    }
    hv[i]=v;
    hi[i]=id;
}
void hpop(){
    int v=hv[hs];
    int id=hi[hs];
    hs--;
    if(hs==0) return;
    int i=1;
    while(1){
        int c=i<<1;
        if(c>hs) break;
        if(c<hs&&hv[c+1]>hv[c]) c++;
        if(hv[c]<=v) break;
        hv[i]=hv[c];
        hi[i]=hi[c];
        i=c;
    }
    hv[i]=v;
    hi[i]=id;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int m=rd();
    int n=rd();
    for(int i=1;i<=m;i++) fa[i]=rd();
    for(int i=1;i<=m;i++) mx[i]=rd();
    fa[0]=mx[0]=0;
    nb=(m+3)>>2;
    pw=1;
    h=0;
    while(pw<nb){
        pw<<=2;
        h++;
    }
    long long lim=1LL+1LL*m*(h+1)+8;
    va=new ull[lim];
    vb=new ull[lim];
    va[0]=vb[0]=0;
    tot=0;
    for(int i=1;i<=m;i++){
        int p=fa[i],v=mx[i];
        int pm=mx[p];
        if(v>pm) pm=v;
        int block=(v-1)>>2,off=(v-1)&3;
        int root=up(fa[p],0,pw,block,off);
        fa[i]=root;
        mx[i]=pm;
    }
    hv=new int[n+2];
    hi=new int[n+2];
    int *bx=new int[n+2];
    int *br=new int[n+2];
    hs=0;
    int bn=0,qn=0;
    ull ans=0;
    for(int i=0;i<n;i++){
        int op=rd();
        if(op==1){
            int x=rd();
            bn++;
            bx[bn]=x;
            br[bn]=0;
            hp(mx[x],bn);
        }else{
            qn++;
            int val=0;
            if(hs>0){
                val=hv[1];
                int b=hi[1];
                hpop();
                br[b]++;
                int used=br[b];
                int root=fa[bx[b]];
                int dep=pl(root);
                if(used<dep){
                    int nxt=kth(root,used+1);
                    hp(nxt,b);
                }
            }
            ans^=(ull)qn*(ull)val;
        }
    }
    cout <<ans <<endl;
    return 0;
}
```

:::
