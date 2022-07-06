class Data(val value: Int) {

    fun printData() {
        println(value)
    }

    companion object {
        const val DEFAULT =-1
        //factory method
        operator fun invoke(value: String): Data = Data(value.toInt())

        // overloading invoke operator
        operator fun invoke(): Data = Data(DEFAULT)
    }
}

Data(123).printData()

Data().printData()