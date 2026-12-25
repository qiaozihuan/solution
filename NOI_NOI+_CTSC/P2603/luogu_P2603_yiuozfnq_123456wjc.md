### 题意简述

现在有一组向量 $P$ 和若干组向量 $Q_i$。可以对 $Q_i$ 中的每一个元素同时做若干次作平移、绕原点旋转、放缩和沿横轴对称翻转四种操作。然后对于每个 $i$ 计算 $Q_i$ 作为子串在 $P$ 中出现了多少次。

### 做法简析

这个问题最大的挑战在于 $Q_i$ 可以任意变换，因此我们需要找到变换中的不变量去做匹配。

首先解决掉翻转变换。对每个 $Q_i$ 创建一个翻转了的副本。之后就不需要考虑翻转了。

我们将序列中的相邻两项做差建成向量，得到一个新向量序列。此时，该序列相邻两项的比值在变换中不变。因此，对 $Q_i,P$ 中每一对相邻差分向量构造向量比值的序列，这个序列就可以用来匹配了。当然，可以考虑放在极坐标系中计算比例，记录夹角和模长之比也可，但是需要小心浮点精度。

考虑使用后缀数组（或 AC 自动机）进行多模式串匹配。对主串建立后缀数组，直接对每个片段二分即可。时间复杂度为 $O((N+L) \log N)$。

### code

```cpp
#include<bits/stdc++.h>
#include<unistd.h>
#include<sys/mman.h>
#include<sys/stat.h>
using namespace std;

struct IO{
    struct stat s;
    char* ibuf;
    char obuf[(1<<24)+10];
	int itop=-1;
	int otop=-1;
	inline char getc(){
		return ibuf[++itop];
	}
	inline void flush(){
		fwrite_unlocked(obuf,1,otop+1,stdout);
		otop=-1;
	}
	inline void putc(char f){
		obuf[++otop]=f;
	}
	inline void read(int &p){
		p=0;
		char f='\0';
        int k=1;
		while((f<'0' || f>'9')){
            if(f=='-') k=-k; 
			f=getc();
		}
		while('0'<=f && f<='9'){
			p=p*10+(f^'0');
			f=getc();
		}
        p*=k;
		return;
	}
	inline void write(int p){
		if(!p){
			putc('0');
			return;
		}
		static char st[8];
		int tp=0;
		while(p){
			st[++tp]=p%10;
			p/=10;
		}
		while(tp){
			putc(st[tp--]^'0');
		}
		return;
	}
	IO(){
        fstat(0,&s);
        ibuf=(char *)mmap(NULL,(1<<24),PROT_READ,MAP_PRIVATE,0,0);
    }
    ~IO(){
    	flush();
	}
}io;

const int M=2e6+10;
const int N=2e5+10;

struct rational{
    long long a,b;
    rational reduce(){
	    if(b<0) a*=-1,b*=-1;
	    int k=__gcd(a,b);
	    return {a/k,b/k};
	}
	rational operator +(rational x){
	    a*=x.b;
		x.a*=b;
		rational res={a+x.a,b*x.b};
	    return res.reduce();
	}
	rational operator -(rational b){
	    b.a*=-1;
	    return (*this)+b;
	}
	rational operator *(rational x){
		rational res={a*x.a,b*x.b};
	    return res.reduce();
	}
	bool operator <(rational x) const {
	    return a*x.b<x.a*b;
	}
	bool operator ==(rational x) const {
	    return a*x.b==b*x.a;
	}
};
struct node{
    rational real;
    rational imag;
    node(pair<int,int> x1,pair<int,int> x2){
	    int k=x2.first*x2.first+x2.second*x2.second;
	    real={x1.first*x2.first+x1.second*x2.second,k};
	    imag={x1.second*x2.first-x1.first*x2.second,k};
	    return;
	}
	bool operator<(node b) const {
	    if(real==b.real) return imag<b.imag;
	    return real<b.real;
	}
	bool operator==(node b) const {
	    return real==b.real && imag==b.imag; 
	}
};

//---------------------------------------------------------------------

pair<int,int> operator-(const pair<int,int> &x1,const pair<int,int> &x2){
    return {x1.first-x2.first,x1.second-x2.second};
}
bool operator==(const vector<node> &a,const vector<node> &b){
	if(a.size()!=b.size()) return false;
	for(unsigned int i=0;i<a.size();i++){
		if(!(a[i]==b[i])) return false;
	}
	return true;
}

//---------------------------------------------------------------------

void insert(vector<node> &a,const vector<pair<int,int> > &vec){
    a.clear();
    a.reserve(vec.size());
    for(unsigned int i=0;i<vec.size()-2;i++){
        a.emplace_back(vec[i+1]-vec[i],vec[i+2]-vec[i+1]);
    }
    return;
}
void read(vector<pair<int,int> > &vec,int k){
	vec.clear();
	vec.reserve(k); 
	for(int j=1;j<=k;j++){
        int l,r;
        io.read(l);
        io.read(r);
        vec.emplace_back(l,r);
    }
    return;
}

//---------------------------------------------------------------------

void build(int *s,int *sa,int n,int p){
	static int rk[2][N*2],buc[N],bd[N];
	int *rank=rk[0],*newrk;
    
    for(int i=1;i<=n;i++) bd[rank[i]=s[i]]++;
    for(int i=1;i<=p;i++) bd[i]+=bd[i-1];
    for(int i=n;i>=1;i--) sa[bd[rank[i]]--]=i;
    
    for(int i=0;(1<<i)<n;i++){
        rank=rk[(i&1)],newrk=rk[(i&1)^1];
        int w=1<<i,cnt=0;
        
        for(int i=n-w+1;i<=n;i++) buc[++cnt]=i;
		for(int i=1;i<=n;i++) if(sa[i]>w) buc[++cnt]=sa[i]-w;
		
		for(int i=0;i<=p;i++) bd[i]=0;
        for(int i=1;i<=n;i++) bd[rank[i]]++;
        for(int i=1;i<=p;i++) bd[i]+=bd[i-1];
        for(int i=n;i>=1;i--) sa[bd[rank[buc[i]]]--]=buc[i];
		
		p=0;
        for(int i=1;i<=n;i++){
            if(rank[sa[i]]==rank[sa[i-1]] && rank[sa[i]+w]==rank[sa[i-1]+w]) newrk[sa[i]]=p;
            else newrk[sa[i]]=++p;
        }
        if(p==n) break;
    }
}
int bound(const vector<node> &s,int *sa,int l,int r,unsigned int x,node k,bool lower){
	int ans=r;
	while(l<r){
		int mid=(l+r)>>1;
		if(sa[mid]+x<s.size() && (k<s[sa[mid]+x] || (lower && (s[sa[mid]+x]==k)))){
			ans=mid;
			r=mid;
		}else l=mid+1;
	}
	return ans;
}

//---------------------------------------------------------------------

vector<node> vec[2*N],s,ds;
vector<pair<int,int> > tmp;

int seq[N],sa[N];
int ans[N];

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	
    int n,m;
    io.read(n);
    io.read(m);
    for(int i=1;i<=m;i++){
        int k;
        io.read(k);
        read(tmp,k);
        insert(vec[i],tmp);
        for(auto &i:tmp){
        	i.second*=-1;
		}
		insert(vec[i+m],tmp);
    }
    read(tmp,n);
    insert(s,tmp);
    
    for(node i:s) ds.push_back(i);
    sort(ds.begin(),ds.end());
    ds.erase(unique(ds.begin(),ds.end()),ds.end());
    for(unsigned int i=0;i<s.size();i++){
    	seq[i+1]=lower_bound(ds.begin(),ds.end(),s[i])-ds.begin()+1; 
	}
	
    build(seq,sa,s.size(),ds.size());
    for(unsigned int i=0;i<s.size();i++) sa[i]=sa[i+1]-1;
    
    for(int i=1;i<=2*m;i++){
    	if(i<=m && vec[i+m]==vec[i]) continue;
    	int l=0,r=s.size();
    	for(unsigned int j=0;j<vec[i].size();j++){
    		l=bound(s,sa,l,r,j,vec[i][j],1);
    		r=bound(s,sa,l,r,j,vec[i][j],0);
    		if(l>=r || !(s[sa[l]+j]==vec[i][j])) goto nxt;
		}
		ans[i-(i>m)*m]+=(r-l);
		nxt:;
	}
	
    for(int i=1;i<=m;i++){
        if(vec[i].empty()) io.write(n-1);
        else io.write(ans[i]);
        io.putc('\n');
    }
}
```
