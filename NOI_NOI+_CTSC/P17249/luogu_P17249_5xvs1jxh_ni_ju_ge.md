验题人题解。

## 思路
先考虑对于一个森林，其答案怎么算。首先记树的个数为 $m$，第 $i$ 棵树的节点数为 $n_i$，直径为 $l_i$，直径端点个数为 $cnt_i$。则易得将这些树组合起来的方案中最长的直径长度为 $m-1+\sum_{i=1}^m l_i$，也就是把每个树的直径连起来。记第 $i$ 棵树是第 $p_i$ 个被连起来的。

接下来考虑单个数选直接端点的方案数怎么算。显然当 $p_i$ 确定时，每棵树接到最终直径上的方案数是独立的。若 $p_i=1$ 或 $p_i=m$，则任意连上一个直径端点都是合法的，此时选直径端点的方案数为 $cnt_i$。若 $2\le p_i<m$，那么会发现，选出的两个端点之间有比直径更短的路径是不合法的情况，于是可以以直径中点为根建树，只能选在不同子树的两个端点，若记 $mid_i$ 表示第 $i$ 棵树的直径中点（若直径长为奇数则为中心边，儿子为连接的两个点），$tot_u$ 代表 $u$ 子树中直径端点个数，$ch_u$ 表示 $u$ 儿子的集合，则有此时的方案数 $f_i=\sum_{u,v\in ch_{mid_i},u\not= v} tot_utot_v=cnt_i^2-\sum_{u\in ch_{mid_i}} tot_u^2$，这里不区分顺序是因为要接到前一个或后一个上。

然后考虑最终组合成直径的方案数。首先要选出两棵树 $u,v$ 分别作为第一个和最后一个，中间的点就可以随意排布，故方案数为

$$\sum_{1\le u,v\le m,u\not= v} cnt_ucnt_v\frac{(m-2)!}{2}\prod_{1\le i\le m,i\not=u,i\not=v} f_i$$

这里要除以二的原因是当 $u,v$ 反过来的时候会多算一遍。整理一下式子，把 $i\not=u,i\not=v$ 去掉,

$$\frac{(m-2)!}{2}\sum_{1\le u,v\le m,u\not= v} \frac{cnt_u}{f_u}\frac{cnt_v}{f_v}\prod_{1\le i\le m} f_i$$

记 $s=\prod_{1\le i\le m} f_i$，把它提到外面后，就可以把 $u\not =v$ 去掉

$$\frac{(m-2)!s}{2}\sum_{1\le u,v\le m,u\not= v} \frac{cnt_u}{f_u}\frac{cnt_v}{f_v}=\frac{(m-2)!s}{2}\left(\left(\sum_{1\le u\le m}\frac{cnt_v}{f_v}\right)^2-\sum_{1\le u\le m}\left(\frac{cnt_v}{f_v}\right)^2\right)$$

记 $g1=\left(\sum_{1\le u\le m}\frac{cnt_v}{f_v}\right)^2,g2=\sum_{1\le u\le m}\left(\frac{cnt_v}{f_v}\right)^2$，则所求即为 $\frac{(m-2)!s}{2}(g1-g2)$。

---

发现正着做是困难的，考虑反着做，边加边边维护答案。如果往一个树上加一个点，那么直径至多增加一，端点也只会移动到相邻点/边，于是考虑启发式合并。下面记 $top_u$ 为以直径中点为根时，$u$ 所在的子树的根。每往树 $i$ 加入一个点 $u$ 时，判断 $dis(u,mid_i)$ 是否大于等于 $\frac{l_i}{2}$，若不满足则不会有任何贡献。若相等，则直接令 $cnt_i\gets cnt_i+1,tot_{top_u}\gets tot_{top_u}+1$；若大于，则 $l_i\gets l_i+1,tot_{mid_i}\gets cnt_i-cnt_{top_u},cnt_i\gets cnt_i-cnt_{top_u}+1,mid_i\gets top_u$，然后再令 $tot_{top_u}\gets 1$（注意这里 $top_u$ 是更新完后的）即可。不理解可以画一下图。这些变化对上面式子的影响显然是可以 $O(1)$ 维护的。

直接在原树上维护距离，使用 dfn 序查 LCA，可以做到 $O(n\log n)$。注意 $f_i$ 不存在逆元的情况要特殊处理。
::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,mod=998244353,LOG=20;
inline int read() {
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9') {
        if(ch=='-') {f=-1;}
        ch=getchar();
    }
    while(ch>='0'&&ch<='9') {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
inline int ksm(int a,int b) {
    a%=mod;
    int res=1;
    while(b) {
        if(b&1) res=(res*a)%mod;
        a=(a*a)%mod;
        b>>=1;
    }
	return res;
}
inline int inv(int a) {
    return ksm(a,mod-2);
}
int n;
int st[N][LOG],lg[N];
int dfn[N],dep[N],fa[N],cnt;
vector<int> G[N];
inline int Min(int x,int y) {
    if(dep[x]==dep[y]) return dfn[x]<dfn[y]?y:x;
    else return dep[x]<dep[y]?x:y;
}
inline void init() {
    lg[0]=-1;
    for(int i=1;i<=n;i++) lg[i]=lg[i>>1]+1;
    for(int i=1;i<LOG;i++) {
        for(int j=1;j<=n;j++) {
            if(j+(1<<i)-1>n) break;
            st[j][i]=Min(st[j][i-1],st[j+(1<<(i-1))][i-1]);
        }
    } 
}
inline int qry(int x,int y) {
    if(x==y) return x;
    if(x>y) swap(x,y);
    if(y==x+1) return st[x+1][0];
    int l=lg[y-x];
    return Min(st[x+1][l],st[y-(1<<l)+1][l]);
}
inline void dfs(int pos) {
    dfn[pos]=++cnt;
    st[cnt][0]=pos;
    for(auto nxt:G[pos]) {
        if(nxt==fa[pos]) continue;
        dep[nxt]=dep[pos]+1;
        fa[nxt]=pos;
        dfs(nxt);
    }
}
inline int dis(int x,int y) {
	//cout<<x<<" "<<y<<" "<<lca(x,y)<<endl;
    return dep[x]+dep[y]-2*dep[fa[qry(dfn[x],dfn[y])]];
}
inline int mdf(int x,int y) {
    if(dfn[x]<dfn[y]) return fa[y];
    int res=qry(dfn[y],dfn[x]);
    if(dep[res]>dep[y]) return res;
    else return fa[y];
}
struct tr {
    int mid[2],ln,cnt[2],sm[2],ans,sz;//cnt=sum tot,sm=sum tot^2
    bool f;//1:odd,0:eve
    vector<int> S;
} blk[N];
int tag[N],tot[N];
inline void add(int id,int x) {
    tag[x]=id,tot[x]=0;
    tr &t=blk[id];
    t.sz++;
    if(!t.f) {
        int ds=dis(x,t.mid[0]);
		//cout<<ds<<endl;
        if(ds<t.ln>>1) return;
        else if(ds==t.ln>>1) {
            t.cnt[0]++;
            int trf=mdf(x,t.mid[0]);
            t.sm[0]-=tot[trf]*tot[trf];
            if(!tot[trf]) t.S.push_back(trf);
            tot[trf]++;
            t.sm[0]+=tot[trf]*tot[trf];
        } else {
            t.ln++,t.f^=1;
            t.mid[1]=mdf(x,t.mid[0]);
            t.cnt[0]-=tot[t.mid[1]];
            tot[t.mid[0]]=t.cnt[0];
			//cout<<t.mid[0]<<" "<<t.cnt[0]<<endl;
            t.cnt[1]=tot[t.mid[1]]=1;
            t.sm[0]=t.sm[1]=0;
        }
    } else {
        int ds1=dis(x,t.mid[0]),ds2=dis(x,t.mid[1]),zd;
        int ds=min(ds1,ds2);
        if(ds1<ds2) zd=0;
        else zd=1;
        if(ds<t.ln>>1) return;
        else if(ds==t.ln>>1) {
            t.cnt[zd]++;
            tot[t.mid[zd]]++;
        } else {
            t.ln++,t.f^=1;
            for(auto i:t.S) tot[i]=0;
            t.S.clear();
            tot[t.mid[zd]]=0;
            int trf=mdf(x,t.mid[zd]);
            tot[trf]=1;
            t.S.push_back(trf);
            t.S.push_back(t.mid[zd^1]);
			//cout<<t.mid[zd^1]<<" "<<(zd^1)<<" "<<t.cnt[zd^1]<<endl;
            tot[t.mid[zd^1]]=t.cnt[zd^1];
            t.cnt[0]=tot[t.mid[zd^1]]+1;
            t.sm[0]=tot[t.mid[zd^1]]*tot[t.mid[zd^1]]+1;
            t.mid[0]=t.mid[1]=t.mid[zd];
        }
    }
    if(!t.f) t.ans=t.cnt[0]*t.cnt[0]-t.sm[0];
    else t.ans=t.cnt[0]*t.cnt[1]*2;
    t.ans=((t.ans)%mod+mod)%mod;
}
inline void join(int pos,int id) {
    add(id,pos);
    for(auto nxt:G[pos]) if(tag[nxt]!=id) join(nxt,id);
}
int sd1,sd2,sm,sp,sl;
bool fl[N];
int ct,dd[N*3],tp,dl,dr;
inline void upd(int id,int f) {
    if(blk[id].ans%mod==0) {
        if(f) {
        	sp++,sl+=blk[id].ln;
            if(fl[id]) return;
            dd[++tp]=id,fl[id]=1,ct++;
            while(ct>0&&!fl[dd[dl]]) dl++;
            while(ct>1&&(!fl[dd[dr]]||dd[dl]==dd[dr])) dr++;
        } else {
        	sp--,sl-=blk[id].ln;
            if(!fl[id]) return;
            fl[id]=0,ct--;
            while(ct>0&&!fl[dd[dl]]) dl++;
            while(ct>1&&(!fl[dd[dr]]||dd[dl]==dd[dr])) dr++;
        }
        return;
    }
    int ins=inv(blk[id].ans),c=blk[id].cnt[0],s=blk[id].cnt[0]+blk[id].cnt[1];
	//cout<<id<<" "<<t.ans<<" "<<t.cnt[0]<<" "<<t.sm[0]<<endl;
    if(f) {
        sp++,sl+=blk[id].ln;
        sm=(sm*blk[id].ans)%mod;
        if(!blk[id].f) sd1=(sd1+c*ins)%mod,sd2=(sd2+((c*c)%mod*ins)%mod*ins)%mod;
        else sd1=(sd1+s*ins)%mod,sd2=(sd2+((s*s)%mod*ins)%mod*ins)%mod;
    } else {
        sp--,sl-=blk[id].ln;
        sm=(sm*ins)%mod;
        if(!blk[id].f) sd1=(sd1-c*ins)%mod,sd2=(sd2-((c*c)%mod*ins)%mod*ins)%mod;
        else sd1=(sd1-s*ins)%mod,sd2=(sd2-((s*s)%mod*ins)%mod*ins)%mod;
        if(sd1<0) sd1=sd1+mod;
        if(sd2<0) sd2=sd2+mod;
    }
    //if(sm<0) cout<<f<<" "<<ins<<" "<<blk[id].ans<<endl;
}
int fac[N],in2;
inline void tini() {
    in2=inv(2);
    fac[0]=1;
    for(int i=1;i<=n;i++) {
		fac[i]=(fac[i-1]*i)%mod;
	}
}
inline int count() {
    if(sp==1) return 1;
    if(ct) {
    	//cout<<"#"<<ct<<" "<<sp<<endl; 
        if(ct>=3) return 0;
        else {
            if(ct==1) {
                int p=dd[dl];
                if(!blk[p].f) return (((blk[p].cnt[0]*fac[sp-2])%mod*sm)%mod*sd1)%mod;
                else return ((((blk[p].cnt[0]+blk[p].cnt[1])*fac[sp-2])%mod*sm)%mod*sd1)%mod;
            }
        }
    }
    return (((fac[sp-2]*sm)%mod*((sd1*sd1-sd2)%mod+mod)%mod)%mod*in2)%mod;
}
struct lin {
    int u,v;
} q[N],ans[N];
signed main() {
    n=read();
    tini();
    for(int i=1;i<n;i++) {
        q[i].u=read();q[i].v=read();
        G[q[i].u].push_back(q[i].v);
        G[q[i].v].push_back(q[i].u);
    }
    dfs(1);
    init();
	sm=1;
    for(int i=1;i<=n;i++) {
        tag[i]=blk[i].mid[0]=blk[i].mid[1]=i;
        blk[i].ln=blk[i].f=blk[i].cnt[1]=blk[i].sm[1]=0;
        blk[i].cnt[0]=blk[i].sm[0]=blk[i].sz=blk[i].ans=1;
        G[i].clear();
        upd(i,1);
    }
    ans[n].u=sl+sp-1,ans[n].v=count();
    for(int i=n-1;i>=1;i--) {
        int u=q[i].u,v=q[i].v;
        int tu=tag[u],tv=tag[v];
        upd(tu,0);upd(tv,0);
        if(blk[tu].sz<=blk[tv].sz) {
            swap(u,v);
            swap(tu,tv);
        }
        join(v,tu);
		//cout<<blk[tu].ln<<endl;
        upd(tu,1);
        ans[i].u=sl+sp-1,ans[i].v=count();
        //cout<<ans[i].u<<" "<<ans[i].v<<endl;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    for(int i=1;i<=n;i++) printf("%lld %lld\n",ans[i].u,ans[i].v);
}
```
::::
