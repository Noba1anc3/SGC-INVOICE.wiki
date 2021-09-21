# Software Engineer - STCA - 1127931

https://careers.microsoft.com/students/us/en/job/1127931/Software-Engineer-STCA-Full-Time-opportunity-for-graduates

As an integral part of the global team working on core products with core technology, Software Technology Center Asia (STCA) plays a significant role contributing to overall Microsoft applications and services products development.

It is dedicated to the development for many Microsoft applications and services products such as Microsoft 365, Bing, Azure, as well as internet and mobile related products. 

The team is focused on a wide spectrum of technologies including machine learning, natural language processing, cloud computing, big data, search engine and online advertising, web and browser. 

Located in Beijing, Suzhou, Taipei and Tokyo, Software Technology Center Asia (STCA) has more than 2000 R&D employees.

As a highly efficient development team, STCA also has mission to develop and improve Microsoft internet products and services in Great China Region, Japan and Korea, it has established many important partnership with local players in these markets.

STCA has a team full of high caliber talent with rich experience and great passion to product, customer and technology. It is a place in which every employee is highly valued. It provides not only world class challenges to solve but opportunities to make world class impact. It encourages every employee to develop and advance their career globally and freely. 

**Responsibilities**

Software engineers (SWEs) dive deep into code and work with fellow programming experts to solve problems and build powerful new tools. You are required to think about the customer to ensure stellar product quality, and you provide technical guidance to PMs as they communicate user needs and product requirements. As a SWE, you are dedicated to producing the world's most advanced software.

**Qualifications**

• Currently pursuing or completed a bachelor's, master's, or PhD degree in computer science, engineering, or related field
• Strongly passionate about software design and programming, capable of learning quickly and continuously; strong interest and curiosity in technology
• Excellent analytical skills and problem-solving skills, obsessed with customers
• Strong technical prowess, including understanding of algorithms, systems architecture and end-user experience
• Ability to think unconventionally to derive creative and innovative solutions
• Demonstrated expertise in feature definition, design and feasibility
• Demonstrated skill in estimating development time

## 笔试

### 第一题

有一个三位数字N和配额K，可以进行K次数字位数加一的操作，试问最多可以把三位数字N加到几

```c++
int solution(int N, int K) {
    string str_N = to_string(N);
    int curNum, quota, num = 0;
    
    for (int i = 0; i < 3; i++){
        curNum = str_N[i] - '0';
        quota = 9 - curNum;
        if (quota < K){
            K -= quota;
            str_N[i] = 9 + '0';
        }
        else{
            str_N[i] += K;
            break;
        }
    }

    num += (str_N[0] - '0') * 100;
    num += (str_N[1] - '0') * 10;
    num += str_N[2] - '0'; 
    return num;
}
```

### 第二题

给出两根长度为A和B的木棍，可以对木棍进行切割，求两根木棍可以切出的最大正方形的边长

```c++
int ok(int t, int A, int B){
    if (A/t + B/t >= 4) return 1;
    return 0;
}

int solution(int A, int B) {
    int left = 0, right = max(A, B) + 1, mid;
    
    while (left + 1 < right){
        mid = (left + right) / 2;
        if (ok(mid, A, B))
            left = mid;
        else
            right = mid;
    }
    return left;
}
```

### 第三题

给出一个数组，操作A以代价X将元素改为0，操作B以代价Y将元素翻转，求数组元素和小于等于0需要的最小代价

```c++
int solution(vector<int> &A, int X, int Y) {
    long long cost = 0, i = A.size() - 1;
    long long sum = accumulate(A.begin(), A.end(), 0);
    sort(A.begin(), A.end());

    for (; i > -1; i--){
        sum -= A[i] * 2;
        cost += Y;
        if (sum <= 0) break;
    }

    if (X >= Y) return cost;
    if (i == A.size() - 1)
        return X * A.size() < Y ? A.size() * X : Y;

    for (; i < A.size(); i++){
        sum += A[i];
        if (sum > 0) break;
        cost -= (Y - X);
    }
    return cost;
}
```