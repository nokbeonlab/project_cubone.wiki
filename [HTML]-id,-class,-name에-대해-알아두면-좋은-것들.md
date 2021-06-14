# id 속성
고유한 식별을 목적으로 하는 경우 사용

# class 속성
재사용을 목적으로 하는 경우 사용

# name 속성
form 컨트롤 요소의 값(value)을 서버로 전송하기 위해 필요한 속성

# id, class, name의 다양한 활용
## 스크립트에서 id로 태크 내부 조작하기 예시 코드

아래는 html로 테이블을 짠 코드이다.

```html
<table id="base-time-table02" class="table02">
    <tbody class="body02">
    <!-- 오전 8시 -->
        <!-- 0 -->
        <tr id="h08_00" class="h08">
            <th rowspan="6" class="tbl-hour">오전 8시</th>
            <th class="tbl-min">0</th>
            <td name="SUN"></td>
            <td name="MON"></td>
            <td name="TUE"></td>
            <td name="WED"></td>
            <td name="THU"></td>
            <td name="FRI"></td>
            <td name="SAT"></td>
        </tr>
        <!-- 10 -->
        <tr id="h08_10" class="h08">
            <th class="tbl-min">10</th>
            <td name="SUN"></td>
            <td name="MON"></td>
            <td name="TUE"></td>
            <td name="WED"></td>
            <td name="THU"></td>
            <td name="FRI"></td>
            <td name="SAT"></td>
        </tr>
    </tbody>
</table>
```

이 코드에서 id와 name을 이용해서 마치 테이블의 (x, y)좌표를 이용해서 접근 하듯이 조작할 수 있다.<br>
아래 처럼 `tr`의 id 앞에는 `#`을 이용하고 `td`는 name으로 접근했다.

```script
$('#base-time-table02 tbody #h' + start_time + '_' + tr_id_min + ' td[name=' + day_index + ']').addClass('active junglebeat');
```

`start_time`, `tr_id_min`, `day_index`는 각각 로직에 맞는 값이 들어있는 변수이다. id를 y축 좌표(row), name을 x축 좌표(column)으로 사용한 예시이다.<br>
간단히 설명을 더하자면, `base-time-table02`라는 id를 가진 테이블의 <tbody> 태그 내부에 `'#h' + start_time + '_' + tr_id_min`라는 id를 가진 tr로 접근한다. 그 해당 row에서 name으로 접근하는 방식이다.<br>
접근한 해당 셀에 `addClass()`로 class추가하였다. 여기서 class는 css에 스타일이 구현되어 있는 class이다.
