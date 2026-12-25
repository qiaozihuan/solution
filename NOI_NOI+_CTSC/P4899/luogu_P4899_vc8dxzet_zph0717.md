不会 Kruskal 重构树，所以我用 bitset 创过了这道题。

令询问的起点是 $s$，终点是 $t$。不难发现走的方式一定是先从 $s$ 只走 $[L,n-1]$ 的结点走到某个点 $u$，再从 $u$ 只走 $[1,R]$ 的结点走到点 $t$。于是有办法走到  $t$ 等价于从 $s$ 只走 $[L,n-1]$ 能走到的点与从 $t$ 只走 $[1,R]$ 能走到的点的交集非空。

由于本题图无向，可以用并查集加 bitset 维护某个编号的前缀/后缀中一个点可以走到的点的集合。具体地，在并查集的每个祖先结点上维护一个维护当前子树是否有某个点的 bitset 即可。~~于是你发现需要追忆同款空间~~，不过你可以只给子树足够大的祖先分配 bitset，较小的只维护 vector 就行。

有了这个并查集之后，从后往前扫一遍记录每个询问中从 $t$ 走 $[1,R]$ 能走到的集合，再从前往后扫一遍求出每个询问中从 $s$ 走 $[L,n-1]$ 能走到的集合，直接看与是否为空。~~于是你发现需要追忆同款空间~~，但是从前往后扫时动态做可以省掉空间，从后往前扫时每次只记录 $10000$ 个询问，以 $20$ 倍常数的代价省掉空间。由于瓶颈是 bitset 的 $O(\frac{n^2}{w})$，所以没事。

所以我们就过了这道题，但是有点卡常。~~我绝对不会告诉你这个 bitset 是 deepseek 写的~~。

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=2000,K=400;
class BitSet {
public:
    static constexpr size_t N = 200001;
    static constexpr size_t BLOCK_BITS = 64;
    static constexpr size_t BLOCK_COUNT = (N + BLOCK_BITS - 1) / BLOCK_BITS; 

    BitSet() { clear(); }

    
    void clear() { bits_.fill(0); }

    
    void set(size_t pos) {
        bits_[pos / BLOCK_BITS] |= (1ULL << (pos % BLOCK_BITS));
    }
    void reset(size_t pos) {
        bits_[pos / BLOCK_BITS] &= ~(1ULL << (pos % BLOCK_BITS));
    }
    bool test(size_t pos) const {
        return bits_[pos / BLOCK_BITS] & (1ULL << (pos % BLOCK_BITS));
    }

    
    BitSet& operator&=(const BitSet& other) {
        for (size_t i = 0; i < BLOCK_COUNT; ++i)
            bits_[i] &= other.bits_[i];
        return *this;
    }

    
    BitSet& operator|=(const BitSet& other) {
        for (size_t i = 0; i < BLOCK_COUNT; ++i)
            bits_[i] |= other.bits_[i];
        return *this;
    }

    
    BitSet& operator^=(const BitSet& other) {
        
        for (size_t i = 0; i < BLOCK_COUNT; ++i)
            bits_[i] ^= other.bits_[i];
        return *this;
    }

    
    bool intersects(const BitSet& other) const {
        for (size_t i = 0; i < BLOCK_COUNT; ++i) {
            if (bits_[i] & other.bits_[i])
                return true;
        }
        return false;
    }

private:
    std::array<uint64_t, BLOCK_COUNT> bits_;
};
struct bcj{
	BitSet bst[501];
	int fa[200001],id[200001],siz[200001],cnt=0;
	vector<int>sbt[200001];
	void init(int n){
		cnt=0;
		for(int i=1;i<=n;i++){
			if(id[i])
				bst[id[i]].clear(),id[i]=0;
			sbt[i].clear();
			fa[i]=i,siz[i]=1,sbt[i].push_back(i);
		}
	}
	int find(int x){
		while(fa[x]!=x)x=fa[x];
		return x;
	}
	int merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y)return 0;
		if(siz[x]<siz[y])swap(x,y); 
		fa[y]=x,siz[x]+=siz[y];
		if(id[x]&&id[y]){
			bst[id[x]]|=bst[id[y]];
			return 1;
		}
		if(siz[x]>=B&&!id[x]){
			cnt++,id[x]=cnt;
			for(int i:sbt[x])bst[id[x]].set(i);
		}
		for(int i:sbt[y])sbt[x].push_back(i);
		if(id[x])for(int i:sbt[y])bst[id[x]].set(i);
		return 1;
	}
}frt,bck;
int n,m,q;
vector<int>to[200001];
struct node{
	int l,r,s,t;
}qry[200001];
vector<int>belf[200001];
vector<int>belb[200001];
int curl,curr;
BitSet mem[10010];
int ans[200001];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		u++,v++;
		to[u].push_back(v),to[v].push_back(u);
	}
	for(int i=1;i<=q;i++){
		cin>>qry[i].s>>qry[i].t>>qry[i].l>>qry[i].r,qry[i].s++,qry[i].t++,qry[i].l++,qry[i].r++;
		belf[qry[i].r].push_back(i);
		belb[qry[i].l].push_back(i);
	}
	curl=1,curr=min(10000,q);
	while(true){
		frt.init(n),bck.init(n);
		for(int i=n;i;i--){
			for(int j:to[i])if(j>i)
				bck.merge(i,j);
			for(int j:belb[i]){
				if(j>=curl&&j<=curr){
					int x=bck.find(qry[j].s);
					if(bck.id[x])mem[j-curl+1]=bck.bst[bck.id[x]];
					else{
						mem[j-curl+1].clear();
						for(int k:bck.sbt[x])mem[j-curl+1].set(k);
					}
				}
			}
		}
		for(int i=1;i<=n;i++){
			for(int j:to[i])if(j<i)
				frt.merge(i,j);
			for(int j:belf[i]){
				if(j>=curl&&j<=curr){
					int x=frt.find(qry[j].t);
					if(frt.id[x])
						ans[j]=frt.bst[frt.id[x]].intersects(mem[j-curl+1]);
					else{
						for(int k:frt.sbt[x])
							if(mem[j-curl+1].test(k))ans[j]=true;
					}
				}
			}
		}
		if(curr==q)break;
		curl+=10000,curr=min(curr+10000,q);
	}
	for(int i=1;i<=q;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```
::::
