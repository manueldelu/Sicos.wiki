        {!! Form::open(['method' => 'DELETE','route' => ['items.destroy', $itemList->id],'style'=>'display:inline']) !!}
	{!! Form::submit('Delete', ['class' => 'btn btn-danger']) !!}
	{!! Form::close() !!}