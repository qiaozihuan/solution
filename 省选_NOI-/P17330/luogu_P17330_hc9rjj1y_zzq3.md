字符串好题，完美体现了优化思想。

先假装我们不会任何字符串算法，只会暴力枚举枚举该如何写：

首先预处理出以每一位为开头的回文串的数量 $cnt_i$。这一步就是一个简单的区间 dp，用 $O(n^2)$ 的时间可以处理完。

然后枚举每一位作为 $j$，暴力往前扩展，得到与 $t$ 串匹配的最大长度 $cntL$，根据乘法原理，最终答案加上 $cntL \times cnt_i$。

# 暴力代码：
```
#include<bits/stdc++.h>
using namespace std;
const int N = 5010;
typedef long long ll;
bool isPalin[N][N];
ll cnt[N],ans;
string s,t;
int main(){
    cin>>s>>t;
    int n = s.size(), m = t.size();
    s = " " + s, t = " " + t;
    for(int len=1;len<=n;len++){
        for(int l=1;l+len-1<=n;l++){
            int r = l+len-1;
            if(len<=2) isPalin[l][r] = (s[l]==s[r]);
            else isPalin[l][r] = (s[l]==s[r]&&isPalin[l+1][r-1]);
            if(isPalin[l][r]) cnt[l]++;
        }
    }
    for(int i=1;i<=n-1;i++){
        ll leftCnt = 0;
        for(int j=1;j<=min(i,m);j++){
            if(s[i-j+1] != t[j]) break;
            ++leftCnt;
        }
        ans += leftCnt * cnt[i+1];
    }
    cout<<ans;
    return 0;
}
```

# 正解思路

好的，现在再假装我们学了很多字符串算法。对于后面的回文部分，很明显要用 manacher 去搞。

继承上文中预处理 $cnt_i$ 的思想，在进行 manacher 的过程中，当我们已经计算完了某位的 $p_i$,就可以获得这一位的左端点即为 $i-p_i+1$。所以以 $i-p_i+1$ 到 $i$ 之间每一位为开头的回文串数量都需要 $+1$。

当然，直接遍历更改的话肯定很慢，所以我们维护差分数组就行了。

```
void manacher_calc(){
    lss = 2*ls+1;
    ss+='#';
    for(int i=0;i<ls;i++){
        ss += s[i]; ss +='#';
    }
    for(int i=0;i<lss;i++) p[i]=0;
    int mid=0,maxr=0;
    for(int i=0;i<lss;i++){
        if(i<=maxr) p[i] = min(p[2*mid - i], maxr-i+1);
        else p[i] = 1;
        while(i-p[i] >=0 && i+p[i] < lss && ss[i-p[i]] == ss[i+p[i]]) p[i]++;
        if(i+p[i]-1 > maxr){
            maxr = i + p[i] - 1;
            mid = i;
        }
        int r = p[i]-1;
        if(r==0) continue;
        int maxl = (i-r)/2;
        int minl = (i-1)/2;
        diff[maxl]++, diff[minl+1]--;
    }
    int sum=0;
    for(int i=0;i<ls;i++){
        sum += diff[i];
        cnt[i+1] = sum;
    }
}
```

然后对于前面的匹配部分，其实 Z 函数可以用近似 $O(1)$ 的时间去求解。但是~~我不会~~，所以我只用了哈希加二分。

对 $s$ 和 $t$ 分别计算前缀哈希，这样就可以在常数时间内判断两个子串是否相等。

接着，对长度 $k$ 进行二分查找，求出最大的匹配长度。

计算公式没变，还是两者相乘后相加。

# 完整代码

```
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int N = 1e6+10, M = 2e6+10;
string s,t,ss;
int p[M],diff[N],cnt[N],ls,lt,lss;
ull base = 1331, pw[N], hs[N], ht[N];
void manacher_calc(){
    lss = 2*ls+1;
    ss+='#';
    for(int i=0;i<ls;i++){
        ss += s[i]; ss +='#';
    }
    for(int i=0;i<lss;i++) p[i]=0;
    int mid=0,maxr=0;
    for(int i=0;i<lss;i++){
        if(i<=maxr) p[i] = min(p[2*mid - i], maxr-i+1);
        else p[i] = 1;
        while(i-p[i] >=0 && i+p[i] < lss && ss[i-p[i]] == ss[i+p[i]]) p[i]++;
        if(i+p[i]-1 > maxr){
            maxr = i + p[i] - 1;
            mid = i;
        }
        int r = p[i]-1;
        if(r==0) continue;
        int maxl = (i-r)/2;
        int minl = (i-1)/2;
        diff[maxl]++, diff[minl+1]--;
    }
    int sum=0;
    for(int i=0;i<ls;i++){
        sum += diff[i];
        cnt[i+1] = sum;
    }
}
void init_hash(){
    reverse(t.begin(),t.end());
    s = " "+s;
    t = " "+t;
    pw[0] = 1;
    for(int i=1;i<=max(ls,lt);i++) pw[i] = pw[i-1]*base;
    for(int i=1;i<=ls;i++) hs[i] = hs[i-1]*base+s[i];
    for(int i=1;i<=lt;i++) ht[i] = ht[i-1]*base+t[i];
}
ull cal_hash(ull h[], int l, int r) {
    return h[r]-h[l-1]*pw[r-l+1];
}
ull match(int pos){
    int l = 1, r = min(pos,lt);
    ull res=0;
    while(l<=r){
        int mid = (l+r)>>1;
        ull hash1 = cal_hash(hs, pos-mid+1, pos);
        ull hash2 = cal_hash(ht, lt-mid+1, lt);
        if(hash1==hash2){
            res = mid;
            l = mid+1;
        }else r = mid-1;
    }
    return res;
}
int main(){
    cin>>s>>t; ls = s.size(), lt = t.size();
    manacher_calc();
    init_hash();
    ull ans = 0;
    for(int i=1;i<ls;i++){
        ull len = match(i); 
        ans += len*cnt[i+1];
    }
    cout<<ans;
    return 0;
}

```

这是蒟蒻第一次写字符串题解，求管理员通过！
