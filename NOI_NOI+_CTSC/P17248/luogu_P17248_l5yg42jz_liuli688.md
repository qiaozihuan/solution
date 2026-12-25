这里是官方题解。

---

考虑一个区间划分成的组有什么性质。

首先，异或的每一组的数的个数必然是 $1$ 或 $2$，其中两个数的组中必然是一个 $1$ 和一个偶数。这是由于对于 $x, y \ge 1, x \oplus y \le x + y \le x \times y$（异或是不进位的加法），因此两个大于 $1$ 的数一定分开乘比异或起来更优。而 $1$ 乘起来没有贡献，只能用于给一个偶数增加 $1$。

因此，所有非 $1$ 的奇数全部乘起来；找出区间的 $1$ 的个数 $w$，设有 $y$ 个偶数，那么把最小的 $w$ 个每个加上 $1$ 后的乘积乘上剩余偶数的乘积即可。如果 $w > y$，多余的 $1$ 不需要管。

$0$ 可以全部忽略，只要给某个数异或上 $0$ 即可。注意全 $0$ 区间还是要特判的，记一个前缀和就行。

---

接下来考虑实现。

问题转化为了求一个区间的奇数乘积、$1$ 和 $0$ 的数量、前 $k$ 小的偶数每个加上 $1$ 后的乘积与剩余偶数的乘积。

前两项是容易用前缀积和逆元、前缀和维护的。后面的可以用主席树维护，通过正常的树上二分 count 即可，找到一个分界点左边是加一后乘积，右边是正常乘积。

因此，树上每个点维护五个信息，分别是子树乘、子树逆元、子树加一乘、子树加一逆元、子树大小。修改也是好维护的，注意逆元不能在递归时算，凭空多一个 log。

---

至此，基本解决了这道题。不过一个最棘手的情况还没有处理，就是 $a_i = 998244353$ 或 $998244352$ 的情况。这种情况由于是模数的倍数所以不存在逆元，除法会出问题。

不过其实也好解决，出现模数会导致模完为 $0$。那么只要在原数组和树上记一下前缀或子树有几个模数就行了，询问时先判一下如果有模数直接返回 $0$ 就行了。

因此，问题在 $\mathcal O(n \log n)$ 时间内得到解决。

整体比较考验码力和精细实现。感谢 @[__TLE__](luogu://user/931539) 与 @[ni_ju_ge](luogu://user/934048) 对思路的贡献。

::::success[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int P = 998244353, N = 5e5 + 10;

int qpow(int a, int b) {
    int res = 1; a %= P;
    for (; b; b >>= 1, a = a * a % P)
        if (b & 1)
            res = res * a % P;
    return res;
}
int inv(int a) {
    return qpow(a, P - 2);
}
int n, m, q, a[N], b[N], so[N], s[N], p[N], cz[N];
int lc[N * 20], rc[N * 20], cnt[N * 20], pp[N * 20], ipp[N * 20], po[N * 20], ipo[N * 20], zc[N * 20];
int root[N], tot;

int kp, ikp, ik, z;
void insert(int& u, int v, int l, int r, int q, int k) {
    u = ++tot;
    lc[u] = lc[v]; rc[u] = rc[v];
    pp[u] = pp[v]; ipp[u] = ipp[v];
    po[u] = po[v]; ipo[u] = ipo[v];
    cnt[u] = cnt[v] + 1;
    zc[u] = zc[v] + z;
    (pp[u] *= kp) %= P;
    (ipp[u] *= ikp) %= P;
    (po[u] *= k % P) %= P;
    (ipo[u] *= ik) %= P;
    if (l == r)
        return ;
    int mid = l + r >> 1;
    if (q <= mid)
        insert(lc[u], lc[v], l, mid, q, k);
    else
        insert(rc[u], rc[v], mid + 1, r, q, k);
}

int querypp(int u, int v) {
    if (zc[v] - zc[u] > 0)
        return 0;
    return pp[v] * ipp[u] % P;
}
int querypo(int u, int v) {
    return po[v] * ipo[u] % P;
}

int query(int u, int v, int l, int r, int k) {
    if (k >= cnt[v] - cnt[u])
        return querypp(u, v);
    if (k == 0)
        return querypo(u, v);
    if (l == r) {
        return qpow(b[l] + 1, k) * qpow(b[l], cnt[v] - cnt[u] - k) % P;
    }
    int mid = l + r >> 1;
    if (k <= cnt[lc[v]] - cnt[lc[u]])
        return query(lc[u], lc[v], l, mid, k) * querypo(rc[u], rc[v]) % P;
    else
        return querypp(lc[u], lc[v]) * query(rc[u], rc[v], mid + 1, r, k - (cnt[lc[v]] - cnt[lc[u]])) % P;
}

signed main() {
    cin.tie(nullptr)->sync_with_stdio(false);
    cin >> n >> q;
    p[0] = 1;
    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
        so[i] = so[i - 1];
        s[i] = s[i - 1] + a[i];
        p[i] = p[i - 1];
        cz[i] = cz[i - 1];
        if (a[i] == 0)
            continue;
        if (a[i] & 1) {
            if (a[i] == 1)
                so[i]++;
            if (a[i] % P == 0)
                cz[i]++;
            else
                p[i] = p[i - 1] * (a[i] % P) % P;
        } else
            b[++m] = a[i];
    }
    sort(b + 1, b + m + 1);
    m = unique(b + 1, b + m + 1) - b - 1;
    pp[0] = ipp[0] = po[0] = ipo[0] = 1;
    for (int i = 1; i <= n; ++i) {
        root[i] = root[i - 1];
        if (a[i] == 0)
            continue;
        if ((a[i] & 1) == 0) {
            kp = (a[i] + 1) % P;
            z = 0;
            if (kp == 0) {
                z = 1;
                kp = ikp = 1;
            } else
                ikp = inv(kp);
            ik = inv(a[i]);
            insert(root[i], root[i - 1], 1, m, lower_bound(b + 1, b + m + 1, a[i]) - b, a[i]);
        }
    }
    for (int l, r, k; q--; ) {
        cin >> l >> r;
        if (s[r] - s[l - 1] == 0) {
            cout << "0\n";
            continue;
        }
        k = so[r] - so[l - 1];
        int odd = cz[r] - cz[l - 1] ? 0 : p[r] * inv(p[l - 1]) % P;
        if (cnt[root[r]] - cnt[root[l - 1]] == 0) {
            cout << odd << '\n';
            continue;
        }
        cout << query(root[l - 1], root[r], 1, m, k) * odd % P << '\n';
    }
    return 0;
}
```

::::

::::success[Code by @[__TLE__](luogu://user/931539)]
```cpp
#include<bits/stdc++.h>
#define int unsigned long long
#define maxn 500005 
#define mod 998244353
#define mp make_pair
#define se second
#define ls(x) a[x].lc
#define rs(x) a[x].rc
using namespace std;
inline int qpow(int x,int base){
    int tmp=x%mod,res=1;
    while(base){
        if(base&1)res=res*tmp%mod;
        tmp=tmp*tmp%mod;
        base>>=1;
    }
    return res;
}
struct node{
    int lc,rc;
    int siz,val,val_p,ny,ny_p;
    node(){
        val=val_p=ny=ny_p=1;
    }
}a[maxn<<3];
int rt[maxn],o[maxn],n,m,_ex[maxn],_exp[maxn],_zer[maxn],s[maxn],_ny[maxn],_ny1[maxn],_to[maxn],_from[maxn],_odd[maxn],_odd_p[maxn],_odds[maxn],T=1,TMP;
priority_queue<pair<int,int> >q;
void ins(int lst,int &now,int l,int r,int fr){
    int tp=_to[fr];
    now=++TMP;
    ls(now)=ls(lst);
    rs(now)=rs(lst);
    a[now].siz=a[lst].siz+1;
    a[now].val=a[lst].val*s[fr]%mod;
    if(s[fr]!=mod-1)a[now].val_p=a[lst].val_p*(s[fr]+1)%mod;
    a[now].ny=a[lst].ny*_ny[fr]%mod;
    if(s[fr]!=mod-1)a[now].ny_p=a[lst].ny_p*_ny1[fr]%mod;
    if(l==r)return;
    int mid=(l+r)>>1;
    if(tp<=mid)ins(ls(lst),ls(now),l,mid,fr);
    else ins(rs(lst),rs(now),mid+1,r,fr);
}
int query_val(int now,int l,int r,int q_x,int q_y){
    if(now==0)return 1;
	if(l>=q_x&&r<=q_y)return a[now].val%mod;
	int mid=(l+r)>>1,res=1;
	if(mid>=q_x)res=res*query_val(ls(now),l,mid,q_x,q_y)%mod;
	if(mid<q_y)res=res*query_val(rs(now),mid+1,r,q_x,q_y)%mod;
	return res;
}
int query_val_p(int now,int l,int r,int q_x,int q_y){
    if(now==0)return 1;
	if(l>=q_x&&r<=q_y)return a[now].val_p%mod;
	int mid=(l+r)>>1,res=1;
	if(mid>=q_x)res=res*query_val_p(ls(now),l,mid,q_x,q_y)%mod;
	if(mid<q_y)res=res*query_val_p(rs(now),mid+1,r,q_x,q_y)%mod;
	return res;
}
int query_ny(int now,int l,int r,int q_x,int q_y){
    if(now==0)return 1;
	if(l>=q_x&&r<=q_y)return a[now].ny%mod;
	int mid=(l+r)>>1,res=1;
	if(mid>=q_x)res=res*query_ny(ls(now),l,mid,q_x,q_y)%mod;
	if(mid<q_y)res=res*query_ny(rs(now),mid+1,r,q_x,q_y)%mod;
	return res;
}
int query_ny_p(int now,int l,int r,int q_x,int q_y){
    if(now==0)return 1;
	if(l>=q_x&&r<=q_y)return a[now].ny_p%mod;
	int mid=(l+r)>>1,res=1;
	if(mid>=q_x)res=res*query_ny_p(ls(now),l,mid,q_x,q_y)%mod;
	if(mid<q_y)res=res*query_ny_p(rs(now),mid+1,r,q_x,q_y)%mod;
	return res;
}
int query_k(int ql,int qr,int now_l,int now_r,int k){
    if(k==1&&ql==qr)return ql;
	int siz_l=a[ls(now_r)].siz-a[ls(now_l)].siz;
	if(siz_l<k)return query_k((ql+qr)/2+1,qr,rs(now_l),rs(now_r),k-siz_l);
	else return query_k(ql,(ql+qr)>>1,ls(now_l),ls(now_r),k);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>s[i];
        _ex[i]=_ex[i-1]+(s[i]==mod);
        _exp[i]=_exp[i-1]+(s[i]==mod-1);
        _zer[i]=_zer[i-1]+(s[i]==0);
        _odds[i]=_odds[i-1]+(s[i]&1);
        o[i]=o[i-1]+(s[i]==1);
        if(s[i]==mod-1)_ny[i]=s[i];
		else if(s[i]!=0&&s[i]!=mod)_ny[i]=qpow(s[i],mod-2);
        if(s[i]!=0&&(s[i]&1)==0){
            if(s[i]!=mod-1)_ny1[i]=qpow(s[i]+1,mod-2);
            q.push(mp(LONG_LONG_MAX-s[i],i));
        }       
    }
    while(!q.empty()){
        _to[q.top().se]=T;
        _from[T]=q.top().se;
        q.pop();T++;
    }
    T--;
    _odd[0]=1;_odd_p[0]=1;
    a[0].val=a[0].val_p=a[0].ny=a[0].ny_p=1;
    for(int i=1;i<=n;i++){
        if(s[i]%2==0){
            _odd[i]=_odd[i-1];
            _odd_p[i]=_odd_p[i-1];
        }
        if(s[i]&1){
        	if(s[i]!=mod){
        		_odd[i]=_odd[i-1]*s[i]%mod;
        		_odd_p[i]=_odd_p[i-1]*_ny[i]%mod;
			}
            else{
                _odd[i]=_odd[i-1];
                _odd_p[i]=_odd_p[i-1];
            }
            rt[i]=rt[i-1];
		}
		else if(s[i]!=0)ins(rt[i-1],rt[i],1,T,i);
        else rt[i]=rt[i-1];
    }
    for(int i=0;i<m;i++){
    	int l,r;
    	cin>>l>>r;
    	if(_ex[l-1]!=_ex[r]){
    		cout<<0<<'\n';
    		continue;
		}
		if(_zer[r]-_zer[l-1]==r-l+1){
    		cout<<0<<'\n';
    		continue;			
		}
        if(_odds[r]-_odds[l-1]+_zer[r]-_zer[l-1]==r-l+1){
            cout<<_odd[r]*_odd_p[l-1]%mod<<'\n';
            continue;
        }
		if(a[rt[r]].siz-a[rt[l-1]].siz<=o[r]-o[l-1]){
            if(_exp[l-1]!=_exp[r])cout<<0<<'\n';
            else cout<<_odd[r]*_odd_p[l-1]%mod*query_val_p(rt[r],1,T,1,T)%mod*query_ny_p(rt[l-1],1,T,1,T)%mod<<'\n';
            continue;
        }
        int pos=o[r]-o[l-1];
        if(pos==0){
            cout<<_odd[r]*_odd_p[l-1]%mod*query_val(rt[r],1,T,1,T)%mod*query_ny(rt[l-1],1,T,1,T)%mod<<'\n';
            continue;
        }
        int K=query_k(1,T,rt[l-1],rt[r],pos);
        if(_exp[l-1]!=_exp[r]&&s[_from[K]]>=mod-1){
            cout<<0<<'\n';
            continue;
        }
        cout<<_odd[r]*_odd_p[l-1]%mod*query_val_p(rt[r],1,T,1,K)%mod*query_ny_p(rt[l-1],1,T,1,K)%mod*query_val(rt[r],1,T,K+1,T)%mod*query_ny(rt[l-1],1,T,K+1,T)%mod<<'\n';
	}
    return 0;
}
```
::::
