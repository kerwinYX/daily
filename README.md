1：当使用mybatis-plus的查询时，会有
.le(Objects.nonNull(pageReq.getMinDays()), HousingBenefitProcessDO::getBenefitStartDate, LocalDate.now().minusDays(pageReq.getMinDays()).atStartOfDay());
这种判断是否为空后再执行的条件，这种情况下，如果判断条件里面的数据参数为null，但是后面的数据有用到这个数据去做执行，也会报错，
Java 在调用方法前会先求值所有参数。因此即便第一个参数为 false，第三个参数 LocalDate.now().minusDays(pageReq.getMinDays()).atStartOfDay() 仍会执行；
